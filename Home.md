URL de los plugins:
[https://capacitorjs.com/docs/apis/camera](https://capacitorjs.com/docs/apis/camera)
[https://github.com/capacitor-community/speech-recognition](https://github.com/capacitor-community/speech-recognition)
[https://github.com/CodetrixStudio/CapacitorGoogleAuth](https://github.com/CodetrixStudio/CapacitorGoogleAuth)

Ojo con el registro en MainActivity.java

``package com.developodo.CapacitorTutorial;`

`import android.os.Bundle;`
`import com.getcapacitor.BridgeActivity;`
`import com.getcapacitor.Plugin;`
`import java.util.ArrayList;`
`import com.codetrixstudio.capacitor.GoogleAuth.GoogleAuth;`
`import com.getcapacitor.community.speechrecognition.SpeechRecognition;`
 
`public class MainActivity extends BridgeActivity {`
  `@Override`
  `public void onCreate(Bundle savedInstanceState) {`
    `super.onCreate(savedInstanceState);`
    `registerPlugin(GoogleAuth.class);`
    `registerPlugin(SpeechRecognition.class);`
  `}`
`}``


Comandos:
ionic start : crear el proyecto
ionic build : crear carpeta www
ng add @angular/pwa : añadir compatibilidad para PWA
ionic cap add android : añadir plataforma android
ionic serve : probar versión web
ionic run cap android : probar en dispositivo o emulador
ionic run cap android -l --external 
ionic cap sync : actualizar tras instalar plugin
ionic cap open : abrir en Android Studio
ionic build --prod : crear PWA
ionic cap build android : crear APK
