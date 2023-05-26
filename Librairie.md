# Qu'est ce qu'une librairie ?  
**Dans le domaine de la programmation, une librairie désigne un entrepôt de code pré-construit utilisable par un public de programmeurs. Ces librairies ont pour but de faciliter le processus de programmation et d'accélérer le développement.**  
---  
## Comment fonctionnent les librairies ?  
**Une librairie doit être intégrée dans votre code pour ensuite utiliser ses fonctions. Il suffit souvent de taper une ligne de commande propre à chaque langage pour appeler la librairie dans votre code. Dans le cadre de notre projet CO2MON, dans le dossier `ThreadAlertv2` les libraires ont été installés dans l'onglet `Librairies` de [platformIO](https://github.com/Knightmore1/Co2_project/wiki/Extention). Quand un programme est compilé avant d'être mis sur la carte ESP32 le programme va consulter le fichier `platformio.ini` et va regarder si les librairies sont installées, sinon il va les installer.**  
![Wiki8](https://user-images.githubusercontent.com/123626872/236147827-799015cf-c359-40ea-a89c-9cc963e6819a.PNG)
![Wiki6](https://user-images.githubusercontent.com/123626872/236147855-1cd7f558-5215-40bd-ba23-992a2a347d18.PNG)

## Comment ajouter des librairies à son projet PlatformIO ?  
**Dans notre cas, nous allons prendre l'exemple du projet CO2MON:**  
**1. Sélectionner l'onglet `Librairies` dans [PlatformIO](https://github.com/Knightmore1/Co2_project/wiki/Extention) (soit en passant par le `Home` ou directement dans le `QUICK ACCESS`.**
![Wiki7](https://user-images.githubusercontent.com/123626872/236146447-59636f09-8b2e-4b14-b0e5-0847bdfe7681.PNG)

**2. Vérifiés si les librairies sont bien installé, pour le vérifier il faut sélectionner `Installed` et regarder sur le bon projet combien de librairie il y a et sont-elles les suivantes :  
-`DHT sensor library for ESPx` (Bibliothèque Arduino ESP pour les capteurs de température et d'humidité DHT11, DHT22, etc).  
-`ESP8266 and ESP32 OLED driver for SSD1306 displays`(Pilote d'affichage I2C pour les écrans OLED SSD1306 connectés à ESP8266, ESP32, Mbed-OS).  
-`FastLED` (FastLED est une bibliothèque permettant de programmer des bandes de leds RGB adressables agissant à la fois comme un pilote et comme une bibliothèque pour la gestion des couleurs).  
-`PubSubClient` (Une bibliothèque client pour la messagerie [MQTT](https://github.com/Knightmore1/Co2_project/blob/MQTT/README.md)).**  
![Wiki9PNG](https://user-images.githubusercontent.com/123626872/236220479-4cb61932-5f7d-4d50-8614-4bd3c2b9b03e.PNG)  

**3. Si ce n'est pas le cas, il faut les installer en cliquant sur `Régistry`. Puis recopier le nom de ces librairies dans la barre de recherche. Une fois l'action faite il faut cliquer sur `Add to Project`.**  
![Wiki10](https://user-images.githubusercontent.com/123626872/236220967-76e1b4a4-9cae-49e3-b043-3d2b82c11cad.PNG)  
![Wiki 12](https://user-images.githubusercontent.com/123626872/236222566-367028fa-ab70-4ac4-b72d-1ad5378591e9.PNG)  

**4. Sélectionner le bon projet sur lequel vous voulez ajouter la librairie, dans notre cas `ThreadAlertV2` puis `Add`.**  
![Wiki13](https://user-images.githubusercontent.com/123626872/236224530-dbbf495c-a76f-4bba-b187-ee2df6f6b63a.PNG)  


