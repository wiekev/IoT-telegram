# IoT-telegram

Dit zijn de stapen om een led strip te besturen via een tekst bericht via telegram.

Begin bij het maken van een telegram account.
Als je dat zoek je in de zoek bar bij chats de naar “botfather” en dan op openen. Dan maak je daar je eigen bot aan, verzin een leuke naam en maak het aan. Als je dat hebt gedaan zie je je key, die hebt je later nodig. 
Maakt een nieuw Arduino bestand aan en voeg een nieuw library toe door links in de balk op de derde tap te staan. Je moet de library “UniversalTelegramBot” installeren. 

<img width="454" height="284" alt="image" src="https://github.com/user-attachments/assets/f8cab4e4-59a7-4df9-8970-6ea393163356" />

 
Voeg op dezelfde manier ook de library “Adafruit_NeoPixel” toe, zorg ervoor dat je degene toevoegt van Benoit Blanchon. 








Als je dat hebt gedaan kan je een voorbeeld code openen. Door file > examples > UniversalTelegramBot > ESP8266 > EchoBot.

<img width="454" height="255" alt="image" src="https://github.com/user-attachments/assets/72e3f4f8-64f7-44f1-8b68-9c1d5bb63fbe" />

 
Als je het hebt geopend moet je je wifi naam en wachtwoord invullen en de key van je gemaakte bot. Of te kijken of het werkt kan je je code uploaden door boven op het pijltje in het rondje te klikken. In je sirial monitor zou dan dit moeten staan: 
WiFi connected. IP address: ……….
Retrieving time: ………..

<img width="454" height="287" alt="image" src="https://github.com/user-attachments/assets/2bf22912-14b3-441f-8e9b-446d11c493ae" />

 
Als je nu een bericht zou sturen naar je bot in telegram zou je die het bericht weer terug moeten sturen.  

<img width="454" height="314" alt="image" src="https://github.com/user-attachments/assets/dde087da-4e31-420c-92af-6eaf5c097f94" />

Voeg nu: Serial.println(bot.messages[i].text); toe in de void handleNewMessages in de for functie  

<img width="454" height="238" alt="image" src="https://github.com/user-attachments/assets/1a5f3edf-edba-4695-8bda-af74eb785422" />

De volgende stap is het slim maken van de bot, door te zorgen dat die een bericht terug kan sturen. Dit doe je door onder de regel die je net hebt toegevoegt de volgende regel toe te voegen: 
bot.sendMessage(bot.messages[i].chat_id, “Alles goed met jouw?”, ""); 
Dit zal ervoor zorgen dat de bot “Alles goed met jouw?” tegen je zal zeggen.  

<img width="454" height="338" alt="image" src="https://github.com/user-attachments/assets/ce8954ca-8994-47b0-8a40-f47849963aba" />

Nu gaan we de led strip toevoegen. Eerst moet je de led strip aansluiten aan je Node board, door de gele kabel op D1, de rode op de 3V en de zwarte op de G aan te sluiten. Voeg dan deze regels toe boven in je bestand onder de andere #define: 
#define LED_PIN    D1       // welke pin je gebruikt (bv. D4 op NodeMCU)
#define LED_COUNT  12        // aantal leds in je strip

Adafruit_NeoPixel strip(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);

 <img width="408" height="338" alt="image" src="https://github.com/user-attachments/assets/2788feab-bb13-4114-9a6a-05bd4c3af483" />


Ook moet je ervoor zorgen dat de led strip als output wordt gezien. Dat doe je door deze regel toe te voegen onder aan de setup: pinMode(LED_PIN, OUTPUT);
 
<img width="454" height="243" alt="image" src="https://github.com/user-attachments/assets/ade4e57a-c18b-4e12-aed7-d35a85eb6b48" />



Nu moeten je het nog koppelen met de tekst die je naar je bot stuurt. Eerst moet je in de for deze regel: bot.sendMessage(bot.messages[i].chat_id, bot.messages[i].text, ""); vervangen voor deze 2 regels:
String text = bot.messages[i].text;
String chat_id = bot.messages[i].chat_id;
Zodat je de verzonden tekst kan opslaan en later kan gebruiken om te kijken hoe je moet antwoorden.
Als je dat hebt moet je alleen nog maar een if else maken. Je wilt dat als je “licht aan” stuurt naar je bot het licht van je led strip aan gaat en als je ‘licht uit” stuurt dat die dan weer uitgaat.
Je moet in de zelfde for functie deze if / else toevoegen:
if (text == "licht aan") {
      Serial.println("Command: licht aan");
      for (int j = 0; j < LED_COUNT; j++) {
        strip.setPixelColor(j, strip.Color(255, 255, 255)); // wit
      }
      strip.show();
      bot.sendMessage(chat_id, "Het licht is aangezet ✅", "");
    } 
    else if (text == "licht uit") {
      Serial.println("Command: licht uit");
      for (int j = 0; j < LED_COUNT; j++) {
        strip.setPixelColor(j, strip.Color(0, 0, 0)); // uit
      }
      strip.show();
      bot.sendMessage(chat_id, "Het licht is uitgezet ❌", "");
    } 
    else {
      bot.sendMessage(chat_id, "Ik begrijp je niet 🤔", "");
    }

    <img width="454" height="368" alt="image" src="https://github.com/user-attachments/assets/8dacd0f6-6db7-4266-aa86-c398f7a4abce" />

 
  
Dit is hoe het er uit zou moeten zien. 
Ook moet je er nog voor zorgen dat de led aan het begin uit staat, dat doe je door het in de setup te zetten. Zet deze regels in de setup:
// LED strip init
  strip.begin();
  strip.show(); // alles uit

 <img width="454" height="368" alt="image" src="https://github.com/user-attachments/assets/f7422cf4-edd9-4d01-bf17-7e419fe8337b" />

 
Nu zou het moeten werken, als je “licht aan” stuurt naar je bot zou het licht van de led strip aan moeten gaan en als je “licht uit” stuurt zou die
