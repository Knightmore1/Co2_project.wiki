# Paramétrage de Putty:  
__1-Lancer Putty et sélectionner "Sérial".__  
![Exemple6](https://user-images.githubusercontent.com/123626872/227471090-1b18cee1-3d9b-483a-b990-247266e38502.PNG)  

__2-Chercher sur quel port COM, votre ESP32 est situé. Pour trouver cette information (sur windows), il faut chercher dans le gestionnaire des périphériques. Une fois trouvé, il faut le rentrer dans Putty, dans la case "Sérial line"__  
![Exemple7](https://user-images.githubusercontent.com/123626872/227482026-9fde7fd9-ad37-455f-80ec-074421725475.PNG)  

__3-Changer la vitesse à "115200" comme dans le programme. Si la vitesse n'est pas modifiée, il y aura une erreur.__  

__4-Remplir la case "Saved Sessions" en donnant un nom pour la configuration qui vient d'être effectuée. Puis sélectionnez la case "Save" pour sauvegarder les configurations. Ce qui vous permettra d'éviter de refaire les configurations à chaque fois que vous souhaitez lancer l'ESP32.__