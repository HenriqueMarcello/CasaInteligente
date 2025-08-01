# CasaInteligente


#include <WiFi.h>
#include <PubSubClient.h>
#include <DHT.h>
#include <U8g2lib.h>
#include <Wire.h>
#include <ESP32Servo.h>

// ---- DEFINIÇÕES DE PINOS ----
#define DHTPIN 4
#define DHTTYPE DHT22
#define LED_AMBIENTE 2
#define LED_CAFE 12
#define LED_ALMOCO 13
#define LED_JANTA 14
#define LED_MQTT 15
#define PORTA_SENSOR 5
#define BOTAO_PIN 19
#define SERVO_PORTA_PIN 18
#define SERVO_JANELA_PIN 23

// ---- OBJETOS ----
DHT dht(DHTPIN, DHTTYPE);
WiFiClient espClient;
PubSubClient client(espClient);
U8G2_SSD1306_128X64_NONAME_F_SW_I2C u8g2(U8G2_R0, SCL, SDA, U8X8_PIN_NONE);
Servo servoPorta;
Servo servoJanela;

// ---- VARIÁVEIS MQTT ----
const char* ssid = "MQTT";
const char* password = "info@134";
const char* mqtt_server = "172.16.10.107";
const int mqtt_porta = 1883;
const char* topicoLuz = "luzes";
const char* topicoRetTemp = "retTemp";
const char* topicoRetUmid = "retUmid";
const char* topicoRetPorta = "retPorta";
const char* topicoRetSequencia = "retSequencia";

unsigned long ultimaLeitura = 0;
int intervaloLeitura = 5000;

// ---- VARIÁVEIS DE SENSOR ----
float temperaturas[5] = {0};
float umidades[5] = {0};
int indiceLeitura = 0;
int totalLeituras = 0;

// ---- SEQUÊNCIA DE TAREFAS ----
bool sistemaAtivo = false;
bool botaoAnterior = HIGH;

enum Estado { ESPERANDO, ABRINDO, CAFE, ALMOCO, JANTA, FINALIZADO };
Estado estadoAtual = ESPERANDO;

unsigned long tempoAnterior = 0;
const unsigned long duracaoTarefa = 3000;
const unsigned long intervaloEntre = 2000;
const unsigned long tempoAbertura = 1000;

bool emIntervalo = false;

void setup_wifi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) delay(500);
}

void reconnect() {
  while (!client.connected()) {
    if (client.connect("ESP32")) {
      client.subscribe(topicoLuz);
    } else {
      delay(5000);
    }
  }
}

void callback(char* topic, byte* payload, unsigned int length) {
  if (strcmp(topic, topicoLuz) == 0) {
    if (payload[0] == '1') {
      sistemaAtivo = true;
      iniciarSequencia();
    } else {
      sistemaAtivo = false;
      pararSequencia();
    }
  }
}

float calcularMedia(float* vetor, int tamanho) {
  float soma = 0;
  for (int i = 0; i < tamanho; i++) soma += vetor[i];
  return soma / tamanho;
}

void atualizarDisplay(float temp, float umid, float mediaTemp, float mediaUmid, String estadoPorta) {
  u8g2.clearBuffer();
  u8g2.setFont(u8g2_font_6x10_tr);
  u8g2.setCursor(0, 10); u8g2.print("Temp: " + String(temp, 1) + "C");
  u8g2.setCursor(0, 22); u8g2.print("Media T: " + String(mediaTemp, 1) + "C");
  u8g2.setCursor(0, 34); u8g2.print("Umid: " + String(umid, 1) + "%");
  u8g2.setCursor(0, 46); u8g2.print("Media U: " + String(mediaUmid, 1) + "%");
  u8g2.setCursor(0, 58); u8g2.print("Porta: " + estadoPorta);
  u8g2.sendBuffer();
}

void iniciarSequencia() {
  servoPorta.write(120);
  servoJanela.write(90);
  digitalWrite(LED_AMBIENTE, HIGH);
  estadoAtual = ABRINDO;
  tempoAnterior = millis();
  emIntervalo = false;
}

void pararSequencia() {
  servoPorta.write(0);
  servoJanela.write(0);
  digitalWrite(LED_AMBIENTE, LOW);
  digitalWrite(LED_CAFE, LOW);
  digitalWrite(LED_ALMOCO, LOW);
  digitalWrite(LED_JANTA, LOW);
  estadoAtual = ESPERANDO;
}

void executarSequencia() {
  unsigned long agora = millis();

  switch (estadoAtual) {
    case ABRINDO:
      if (agora - tempoAnterior >= tempoAbertura) {
        estadoAtual = CAFE;
        tempoAnterior = millis();
        client.publish(topicoRetSequencia, "Porta e janela abertas. Iniciando Café.");
      }
      break;
    case CAFE:
      if (!emIntervalo) {
        digitalWrite(LED_CAFE, HIGH);
        if (agora - tempoAnterior >= duracaoTarefa) {
          digitalWrite(LED_CAFE, LOW);
          estadoAtual = ALMOCO;
          tempoAnterior = millis();
          emIntervalo = true;
          client.publish(topicoRetSequencia, "Café finalizado. Iniciando Almoço.");
        }
      }
      break;
    case ALMOCO:
      if (!emIntervalo) {
        digitalWrite(LED_ALMOCO, HIGH);
        if (agora - tempoAnterior >= duracaoTarefa) {
          digitalWrite(LED_ALMOCO, LOW);
          estadoAtual = JANTA;
          tempoAnterior = millis();
          emIntervalo = true;
          client.publish(topicoRetSequencia, "Almoço finalizado. Iniciando Janta.");
        }
      }
      break;
    case JANTA:
      if (!emIntervalo) {
        digitalWrite(LED_JANTA, HIGH);
        if (agora - tempoAnterior >= duracaoTarefa) {
          digitalWrite(LED_JANTA, LOW);
          estadoAtual = FINALIZADO;
          tempoAnterior = millis();
          emIntervalo = true;
          client.publish(topicoRetSequencia, "Janta finalizada.");
        }
      }
      break;
    case FINALIZADO:
      sistemaAtivo = false;
      client.publish(topicoRetSequencia, "Sequência concluída.");
      break;
    default:
      break;
  }

  if (emIntervalo && (agora - tempoAnterior >= intervaloEntre)) {
    emIntervalo = false;
    tempoAnterior = millis();
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(BOTAO_PIN, INPUT_PULLUP);
  pinMode(LED_AMBIENTE, OUTPUT);
  pinMode(LED_CAFE, OUTPUT);
  pinMode(LED_ALMOCO, OUTPUT);
  pinMode(LED_JANTA, OUTPUT);
  pinMode(LED_MQTT, OUTPUT);
  pinMode(PORTA_SENSOR, INPUT_PULLUP);

  servoPorta.attach(SERVO_PORTA_PIN);
  servoJanela.attach(SERVO_JANELA_PIN);
  servoPorta.write(0);
  servoJanela.write(0);

  setup_wifi();
  client.setServer(mqtt_server, mqtt_porta);
  client.setCallback(callback);
  dht.begin();
  u8g2.begin();
}

void loop() {
  if (!client.connected()) reconnect();
  client.loop();

  bool leituraBotao = digitalRead(BOTAO_PIN);
  if (leituraBotao == LOW && botaoAnterior == HIGH) {
    sistemaAtivo = !sistemaAtivo;
    delay(200);
    if (sistemaAtivo) iniciarSequencia();
    else pararSequencia();
  }
  botaoAnterior = leituraBotao;

  if (sistemaAtivo) executarSequencia();

  unsigned long agora = millis();
  if (agora - ultimaLeitura > intervaloLeitura) {
    ultimaLeitura = agora;

    float temperatura = dht.readTemperature();
    float umidade = dht.readHumidity();
    if (isnan(temperatura) || isnan(umidade)) return;

    temperaturas[indiceLeitura] = temperatura;
    umidades[indiceLeitura] = umidade;
    indiceLeitura = (indiceLeitura + 1) % 5;
    if (totalLeituras < 5) totalLeituras++;

    float mediaT = calcularMedia(temperaturas, totalLeituras);
    float mediaU = calcularMedia(umidades, totalLeituras);

    char tempStr[8], umidStr[8];
    dtostrf(temperatura, 4, 1, tempStr);
    dtostrf(umidade, 4, 1, umidStr);
    client.publish(topicoRetTemp, tempStr);
    client.publish(topicoRetUmid, umidStr);

    String estadoPorta = digitalRead(PORTA_SENSOR) ? "Aberta" : "Fechada";
    String estadoAmbiente = digitalRead(LED_AMBIENTE) ? "Ligado" : "Desligado";

    client.publish(topicoRetPorta, estadoPorta.c_str());
    //client.publish(topicoLuz, estadoAmbiente.c_str());

    atualizarDisplay(temperatura, umidade, mediaT, mediaU, estadoPorta);
