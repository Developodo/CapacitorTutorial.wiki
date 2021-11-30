VideoTutoriales: [https://youtube.com/playlist?list=PLuF0YXOhsccBr-5g-GZViBzJZCG_XpbJk](https://youtube.com/playlist?list=PLuF0YXOhsccBr-5g-GZViBzJZCG_XpbJk)

URL de los plugins:
### [https://capacitorjs.com/docs/apis/camera](https://capacitorjs.com/docs/apis/camera) 
### [https://github.com/capacitor-community/speech-recognition](https://github.com/capacitor-community/speech-recognition)
### [https://github.com/CodetrixStudio/CapacitorGoogleAuth](https://github.com/CodetrixStudio/CapacitorGoogleAuth)

Ojo con el registro en MainActivity.java

##### _package com.developodo.CapacitorTutorial;_

##### _import android.os.Bundle;_
##### _import com.getcapacitor.BridgeActivity;_
##### _import com.getcapacitor.Plugin;_
##### _import java.util.ArrayList;_
##### _import com.codetrixstudio.capacitor.GoogleAuth.GoogleAuth;_
##### _import com.getcapacitor.community.speechrecognition.SpeechRecognition;_
#####  
##### _public class MainActivity extends BridgeActivity {_
#####   _@Override_
#####   _public void onCreate(Bundle savedInstanceState) {_
#####     _super.onCreate(savedInstanceState);_
#####     _registerPlugin(GoogleAuth.class);_
#####     _registerPlugin(SpeechRecognition.class);_
#####   _}_
##### _}_


Comandos:
### ionic start : crear el proyecto
### ionic build : crear carpeta www
### ng add @angular/pwa : añadir compatibilidad para PWA
### ionic cap add android : añadir plataforma android
### ionic serve : probar versión web
### ionic run cap android : probar en dispositivo o emulador
### ionic run cap android -l --external 
### ionic cap sync : actualizar tras instalar plugin
### ionic cap open : abrir en Android Studio
### ionic build --prod : crear PWA
### ionic cap build android : crear APK


[RELEASE APK](https://github.com/Developodo/CapacitorTutorial/releases/tag/Alpha)