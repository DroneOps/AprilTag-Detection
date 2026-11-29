# Sesión 2026-11-27

Veredictos por vuelo en `resumen.txt`; bitácoras en `vuelos/`.

## 00:28

Grabación del video final (sin competencia), tags de 15 cm (--mission config/mission_tags_15cm.json). Notas sacadas de las bitácoras. 11:45, circuito 2-3-10-7: ejecutó el 2 y terminó por 18 s sin ver tag. 11:50, el mejor vuelo (159 s): ejecutó 2, 3, otra vez el 2 (de regreso tras el 180) y el 10; vio el 7 pero ya detrás (-25 y -48 cm), lo perdió y se paró a mano con q. 11:57: no despegó (batería 27 %, luego 82 °C). 12:02: aterrizó solo por 'el dron no obedece' (pidió subir y bajó 36 cm en 0.7 s): revisar IMU y hélices. 12:04 y 12:05: ejecutó el 3 y terminó por 18 s sin ver tag (el tiempo se había cambiado en mission_tags.json, que la misión con espejo no lee). 12:09, último vuelo, con advance_fb 20 y advance_timeout_s 30 en mission_espejo.json (cambio local): ejecutó 3 (centrado incompleto), el flip del 4 bien (125 cm, mínimo 119 después) y aterrizó en el 7. El video es videos/final_2_3_10_7.mp4 y solo tiene este último vuelo: --record con el mismo nombre se sobrescribe.
