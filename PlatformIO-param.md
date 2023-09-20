## Visual Studio Code :

	env :esp32dev

Erase memory flash ESP32 :

	//mac linux:
	
	esptool.py --chip esp32 --port /dev/cu.usbserial-0001 erase_flash
	
	//sur windows:
	
	esptool.py --chip esp32 erase_flash

Attention commande à lancer depuis le répertoire du projet ModuleAir !!!!

Lorsque l'on build pour la première fois:

1. Vérifier que dans la biblio PxMatrix.h tous les `SPI` soient remplacé par des `SPI_H`
2. Copier le contenu de `Fonts/glcfont_mod.c` dans `.pio/libdeps/esp32dev/Adafruit GFX Library/glcdfont.c`

Utiliser la commande (sur PC) `xcopy "C:\Users\Paul\code_local\ModuleAir_V2.1\Fonts\glcdfont_mod.c" "C:\Users\Paul\code_local\ModuleAir_V2.1\.pio\libdeps\esp32\Adafruit GFX Library\glcdfont.c"`
