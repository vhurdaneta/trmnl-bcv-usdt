# TRMNL · BCV × USDT

Pantalla de tinta electrónica para comparar las tasas oficiales USD/VES y EUR/VES del Banco Central de Venezuela con las ofertas de USDT/VES en Binance P2P. Muestra la brecha porcentual, el promedio diario y la evolución de los últimos 30 días.

![Vista del tablero de tasas](assets/preview.png)

## Cómo llega el dato a la pantalla

Desde el 26 de noviembre de 2026, el cálculo periódico se ejecuta en AWS Lightsail. GitHub Actions fue el programador anterior. GitHub sigue alojando el archivo que consulta TRMNL.

1. En Lightsail, cron inicia el script de automatización cada cinco minutos.
2. El programa de cálculo genera [data/output.json](data/output.json) y mantiene el historial de tasas y muestras.
3. El script de Lightsail sincroniza el repositorio con `git pull`, ejecuta `fetch_rates.py`, prepara los datos con `git add`, crea un commit y ejecuta `git push` hacia GitHub. El archivo que lee la pantalla es `data/output.json` de la rama `master`.
4. TRMNL consulta la URL pública mediante HTTP GET con la estrategia **Polling**. El intervalo de refresco de la pantalla se configura por separado.

La hora de ejecución, la publicación en GitHub y el refresco del dispositivo pueden diferir. Una ejecución reciente tampoco implica que el BCV haya publicado una tasa nueva.

## Usar el plugin en TRMNL

Crea un plugin privado con estos ajustes.

| Ajuste | Valor |
|---|---|
| Strategy | Polling |
| Polling Verb | GET |
| Polling URL | [JSON público de tasas](https://raw.githubusercontent.com/vhurdaneta/trmnl-bcv-usdt/master/data/output.json) |
| Intervalo sugerido | 15 minutos |

Copia esta dirección en el campo **Polling URL**.

```text
https://raw.githubusercontent.com/vhurdaneta/trmnl-bcv-usdt/master/data/output.json
```

En el editor de TRMNL, pega [full.liquid](src/full.liquid) en la vista completa y [quadrant.liquid](src/quadrant.liquid) en la vista de cuadrante. Si publicas desde tu propio repositorio, sustituye el propietario, el nombre y la rama en la URL.

## Cómo interpretar las cifras

- **BCV.** La ventana de consulta comienza a las 00:00 y termina antes de las 14:00, hora de Venezuela (UTC−4). Fuera de esa ventana, el programa reutiliza la última tasa guardada. Los límites se definen en [rates_server.py](rates_server.py) mediante `BCV_FETCH_HOUR_START` y `BCV_FETCH_HOUR_END`.
- **USDT.** Se analizan hasta 100 anuncios por lado en Binance P2P. Las medianas de compra y venta representan ofertas disponibles en el momento de la consulta. El promedio diario reúne las muestras del día.
- **Brecha.** Se calcula como `(USDT − BCV) / BCV × 100` para el dólar, con ambas cifras expresadas en bolívares.
- **Variación.** Se compara con la última tasa distinta para evitar que varios días con el mismo valor oculten el último movimiento.

## Prueba local

Usa una copia independiente del repositorio. En Windows, desde la raíz del proyecto en PowerShell, ejecuta estos comandos con Python 3.

```powershell
py -3 -m venv .venv
& .\.venv\Scripts\python.exe -m pip install requests beautifulsoup4 urllib3
& .\.venv\Scripts\python.exe fetch_rates.py
& .\.venv\Scripts\python.exe -m json.tool data/output.json > $null
```

En Linux o macOS, desde la raíz del proyecto con Python 3, ejecuta lo siguiente.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install requests beautifulsoup4 urllib3
.venv/bin/python fetch_rates.py
.venv/bin/python -m json.tool data/output.json > /dev/null
```

La prueba consulta las fuentes externas y puede modificar el JSON y los CSV locales. Revisa los cambios antes de publicar. Para probar el servidor local, ejecuta `.venv/bin/python rates_server.py` y abre [el resumen local](http://localhost:8000/summary.json).

Para previsualizar las plantillas desde la raíz del repositorio con Docker en Bash, usa este comando.

```bash
docker run --rm -p 127.0.0.1:4567:4567 -v "$PWD:/plugin" trmnl/trmnlp serve
```

## Operación y diagnóstico

| Si observas esto | Qué revisar |
|---|---|
| El JSON local dejó de cambiar | Comprueba cron, los registros de ejecución y la respuesta de cada fuente. |
| El JSON local está al día y el público quedó atrás | Compara el archivo generado con el de GitHub y revisa los errores de publicación. |
| El JSON público está al día y TRMNL muestra cifras anteriores | Comprueba la URL, el último sondeo y la última sincronización de la pantalla. |
| Cambia USDT y el BCV sigue igual | Verifica la ventana de consulta y la fecha de la última tasa oficial disponible. |

Mantén un solo proceso encargado de publicar los datos. Si reactivas un flujo de GitHub Actions, evita que coincida con el proceso de Lightsail sobre la misma rama. Conserva las credenciales fuera del repositorio y publica únicamente información apta para acceso público.

## Archivos principales

| Archivo | Función |
|---|---|
| [fetch_rates.py](fetch_rates.py) | Ejecuta un ciclo y escribe el resumen JSON. |
| [rates_server.py](rates_server.py) | Consulta las fuentes, calcula los indicadores y prepara el historial. |
| [data/rates_history.csv](data/rates_history.csv) | Serie diaria. |
| [data/binance_samples.csv](data/binance_samples.csv) | Muestras intradía. |
| [src/](src/) | Plantillas Liquid de TRMNL. |

## Licencia

MIT. Hecho para la comunidad venezolana.
