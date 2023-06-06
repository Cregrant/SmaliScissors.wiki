# Постоянные замены
Если нужно применить правило к некоторым файлам из `AndroidManifest.xml`, то удобно использовать готовые ключевые слова, вместо поиска пути вручную. Для работы должен быть декомпилирован `AndroidManifest.xml`.  

Поддерживаемые замены на примере **Open Camera**:  

`[APPLICATION]` - `<application>` из манифеста:  
Правило изменит `smali/net/sourceforge/opencamera/OpenCameraApplication.smali`  

`[ACTIVITIES]` - все `<activity>` в манифесте:  
Правило изменит `smali/net/sourceforge/opencamera/MainActivity.smali`  
Правило изменит `smali/net/sourceforge/opencamera/remotecontrol/DeviceScanner.smali`  
Правило изменит `smali/net/sourceforge/opencamera/TakePhoto.smali`  

`[LAUNCHER_ACTIVITIES]` - все `<activity>` в манифесте, имеющие `android.intent.category.LAUNCHER` (запуск из лаунчера):  
Правило изменит `smali/net/sourceforge/opencamera/MainActivity.smali`  

## Примеры


```
[MATCH_REPLACE]
TARGET:
[APPLICATION]
MATCH:
 hi 
REGEX:
true
REPLACE:
 hello 
[/MATCH_REPLACE]
```
