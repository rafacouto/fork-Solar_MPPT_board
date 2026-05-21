# Regata Solar 2026
Para a Regata Solar 2026 é necesario realizar algúns cambios no firmware para facela funcionar cos compoñentes que se proporcionan.

Concretamente hai un **erro no porto A0 do Arduino Nano** que imposibilita a utilización do IN1/OUT1 para o control do ESC/Variador.

Para poder utilizar a placa co Arduino Nano entregado na edición de 2026 han de realizarse os seguintes pasos:

### Hardware
1. Conectar a saída do canal elixido para controlar o ESC do receptor ao conector IN2 da placa
2. Conectar a saída da placa OUT2 á entrada do ESC

### Software
Configurar o firmware da seguinte maneira
1. Cambiar a liña 120 do ficheiro **MPPT_fw.ino**:
```console
-    speed = map(rcT[0],1000,2000,0,100);
+    speed = map(rcT[1],1000,2000,0,100);
```
Con isto usamos para o control de velocidade o IN2 da placa (que está conectado ao A1 do Arduino Nano)

2. Cambiar a liña 1 do ficheiro **esc.h**:
```console
-#define ESC_pin     9
+#define ESC_pin     8
```
Este cambio implica que agora a saída do control de velocidade, onde conectamos o ESC, é o OUT2 (que está conectado ao pin 8 do Arduino Nano)

4. Se queremos cambiar o momento no que entra o control de velocidade automático, o parámetro que temos que buscar está no ficheiro **MPPT_fw.ino**
```console
#define PO_ENABLE_SPEED 30
```
Por defecto, a partir do 30% de stick do mando, a velocidade axústase sempre ao máximo do que dea o panel solar.

Pódese cambiar este parámetro, en función das condicións ambientais, para axustalo ás nosas necesidades particulares.
