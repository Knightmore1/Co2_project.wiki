  __Si vous ne souhaitez pas utiliser le terminal fournis directement avec visual Studio vous pouvez vous connecter en série avec le logiciel "Putty"__  
# Parametrage de Putty:  
__1-Lancer Putty et selectionner "Sérial".__  
![Exemple6](https://user-images.githubusercontent.com/123626872/227471090-1b18cee1-3d9b-483a-b990-247266e38502.PNG)  

__2-Chercher sur quel port COM, votre ESP32 est située. Pour trouver cette information (sur windows), il faut chercher dans le gestionnaire des periphériques. Une fois trouvé, il faut le rentré dans Putty, dans la case "Sérial line"__  
![Exemple7](https://user-images.githubusercontent.com/123626872/227482026-9fde7fd9-ad37-455f-80ec-074421725475.PNG)  

__3-Changer la vitesse à "115200" comme dans le programme. Si la vitesse n'est pas modifié, il y aura une erreur.__  

__4-Remplir la case "Saved Sessions" en donnant un nom pour la configuration qui viens d'être effectuée. Puis selectionner la case "Save" pour sauvegrader les configurations. Ce qui vous permettra d'éviter de refaire les configurations a chaque fois que vous souhaitez lancer l'ESP32.__