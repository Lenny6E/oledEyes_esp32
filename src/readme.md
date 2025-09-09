

#include <WiFi.h>
#include <HTTPClient.h>

// Replace with your Wi-Fi credentials
const char* ssid = "MagentaWLAN-8B6L";
const char* password = "23281823065812086728";

// Ollama server IP and endpoint
const char* serverName = "http://192.168.2.142:11434/api/generate";

void sendOllamaRequest() {
  if (WiFi.status() == WL_CONNECTED) {
    HTTPClient http;
    http.begin(serverName);
    http.addHeader("Content-Type", "application/json");

    // Use stream: false to avoid chunked responses
    String jsonPayload = R"rawliteral(
      {
        "model": "smollm2:135m3",
        "prompt": "Why is the sky blue?",
        "stream": false
      }
    )rawliteral";

    int httpResponseCode = http.POST(jsonPayload);
    Serial.println(httpResponseCode);
    if (httpResponseCode > 0) {
      String response = http.getString();
      Serial.println("Response:");
      Serial.println(response);
    } else {
      Serial.print("Error on sending POST: ");
      Serial.println(httpResponseCode);
    }

    http.end();
  } else {
    Serial.println("WiFi not connected");
  }
}

void setup() {
  Serial.begin(115200);
  delay(1000);

  // Connect to Wi-Fi
  Serial.print("Connecting to WiFi");
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi connected!");

  sendOllamaRequest();
}

void loop() {
  // Do nothing
}
