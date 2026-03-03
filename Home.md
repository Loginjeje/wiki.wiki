# Nom del control
Process

# URL Documentació Microsoft
https://learn.microsoft.com/es-es/dotnet/api/system.diagnostics.process?view=net-10.0

# Descripció de la funció del control
El component Process permet a el teu Windows form interactuí amb altres parts del ordinador com controlar aplicacions externes al form

# Propietats més significatives
StartInfo: És el conjunt de configuració principal per iniciar el procés.

FileName: Indica la ruta del programa (ex: .exe) o el fitxer que es vol obrir.

Arguments: Permet passar ordres addicionals al programa en obrir-se.

WindowStyle: Defineix si la finestra del nou programa apareix normal, maximitzada, minimitzada o oculta.

# Events més significatius
OutputDataReceived: Recull el text o dades que el programa extern va generant mentre s'executa.

ErrorDataReceived: S'activa si el programa extern detecta un error i envia informació sobre la fallada.

Exited: S'activa quan el programa extern es tanca.

# Exemples d'ús
Associaes el mètode .Start() a l'esdeveniment Click d'un botó. Quan fas clic, s'executa el programa configurat a la propietat FileName (per exemple, chrome.exe o notepad.exe).

# Demostració en vídeo de les capacitats del control
<img width="1126" height="817" alt="image" src="https://github.com/user-attachments/assets/1426db02-f5f2-43da-965e-3e805dc2d8ac" />
# Link Snippet
https://github.com/Loginjeje/wiki/blob/80a83ceaf6606e9a54d0e1395bbc47caa53dc7e3/WinFormsApp1/Form1.cs#L20C1-L24C1

# Codi de referència per l'snippet
       private void button1_Click(object sender, EventArgs e)
       {
           process1.StartInfo.FileName = "notepad.exe";
           process1.Start();
       }
