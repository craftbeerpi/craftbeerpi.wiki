### **Hier die wichtigsten Befehle rund um den Betrieb:**

* In den Unterordner vom craftbeerpi wechseln.

        cd craftbeerpi

* Installationsskript ausführen:

        sudo ./install.sh

* Server manuell starten / stopen / Status einsehen:

        sudo /etc/init.d/craftbeerpiboot start

        sudo /etc/init.d/craftbeerpiboot stop

        sudo /etc/init.d/craftbeerpiboot status

* alternativ im craftbeerpi-Ordner (hiermit sieht man alles was der Server macht, in Textform):

        sudo python runserver.py

* Wenn beim Serverstart Module fehlen können diese nachinstalliert werden:

        sudo pip install -r requirements.txt

* alternativ:

        sudo pip install FEHLENDES MODUL EINTRAGEN

____

* Standardmäßig hat der Raspberry einen **"Power Saving Mode"** aktiviert. Das heißt es werden die USB Ports von Zeit zu Zeit deaktiviert. Hierzu mit _sudo nano /etc/modprobe.d/8192cu.conf_ folgende Zeile eintragen:

    options 8192cu rtw_power_mgnt=0 rtw_enusbss=1 rtw_ips_mode=1
