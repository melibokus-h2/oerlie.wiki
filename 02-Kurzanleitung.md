Die grundsätzliche Vorgehnsweise ist möglichst vorhandene Standards/Lösungen wie sie sind zu nutzen und nur dort, wo es für die Zwecke von oerlie zwingend erforderlich ist, einzugreifen.

So werden für die Einrichtung von oerlie die Standardanleitungen/Vorgehensweisen genutzt. Wo das nicht ausreicht, gibt es Anleitungen zum "Klicken" auf der graphischen Benutzeroberfläche von Kodi sowie Befehlslisten/Skripte zur Eingabe auf der Kommadooberfläche des Einplatinenrechners. Letztere sind in einfachen Textdateien zusammengefasst und in der komprimierten Datei oerlie.zip unter Download enthalten.

### LibreELEC/Kodi auf SD-Karte für den Einplatinenrechner vorbereiten.

### LibreELEC/Kodi auf Einplatinenrechner in Betrieb nehmen und einrichten.
   >  >Welcome
>     Next
>     >Hostname: oerlie
>     Next
>     >The following Networks are currently available
>     Next (if only one as expected, otherwise select appropriate, also good opportunity to notice the IP adress mentioned, somewhat like 192.168.172.22)
>     >Configure Services
>     Enable SSH and Samba (default only samba is enabled)
>     Next
>     >Thank you
>     Next

Navigate to Configuration (toothed wheel)>LibereELEC>System>Keyboard to select your local keyboard layout.
In my case: de
.
Navigate to Configuration (toothed wheel)>LibereELEC>Services to enable Bluetooth service if needed.
.
Navigate to Configuration (toothed wheel)>LibereELEC>Bluetooth to connect to Bluetooth devices.
.
Navigate to Configuration (toothed wheel)>Interface settings>Regional>keyboard layouts to deselect English QWERTY and select your local layout.
In my case: German QWERTZ
.
Navigate to Configuration (toothed wheel)>Interface settings>Region default format to select your region
In my case: Central Europe
.
Navigate to Configuration (toothed wheel)>Interface settings>Timezone country to select your timezone
In my case: Germany
.
Navigate to AddOns > PVR clients > TVheadend HTSP client (Tvheadend HTSP Client, no further configuration needed).
.
Navigate to AddOns > Services > TVheadend and install (Tvheadend libreelec.tv Server, heavy further configuration needed, but none with the GUI you are just working with).
.
Navigate to Configuration (toothed wheel)>System information and note the IP address of your LibreELEC/ODROID device.
.
Navigate to Configuration (toothed wheel)>LibereELEC>System>Backup>Create System and Kodi Backup in order to create a backup of your work so far by simply selecting "ok" without changing the directory location.


### TVHeadend TV-Streamimg-Software einrichten