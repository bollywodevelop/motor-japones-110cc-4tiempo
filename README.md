# Simulador del motor Yamaha Crux (YD110D-4)

Un simulador 3D interactivo del motor monocilíndrico de 4 tiempos de la Yamaha Crux Rev 2016–2017 (YD110D-4) que puedes ver funcionar y desarmar pieza por pieza. Es una sola página HTML que funciona sin conexión y no necesita instalar nada.

![Motor armado](docs/armado.png)

## Qué hace

- **El motor en marcha:** cigüeñal, biela, pistón, árbol de levas, balancines, válvulas y cadena de distribución, todo movido por el mismo ángulo del cigüeñal.
- **Botones por subsistema:** distribución, pistón y biela, embrague, caja de 4 velocidades, encendido y lubricación. Al pulsar uno, la cámara va a esa parte y el resto se vuelve transparente.
- **Despiece de 201 piezas:** tornillos, tapas, aletas, discos de embrague, piñones y cada eslabón de la cadena salen por separado y se vuelven a armar.
- **Banco de pruebas:** acelerador, mezcla aire-gasolina, par, potencia y velocidad en cada marcha.
- **Gráficas en vivo:** ciclo de 4 tiempos, presión en la cámara, diagrama de distribución y diagrama presión-volumen.
- **Sonido** sincronizado con cada explosión y **recorrido automático** cuando nadie lo toca.

![Despiece](docs/despiece.png)

## Cómo usarlo

Abre `index.html` en cualquier navegador moderno. Para publicarlo en línea, activa GitHub Pages en este repositorio (Settings → Pages → rama `main`, carpeta raíz).

Teclas: espacio pausa · ← → avanza 15° · ↑ ↓ régimen · W / S acelerador · D / A desarma y arma · 1–5 cámaras · M sonido · H oculta la interfaz.

## Compilar desde el código

Necesitas Node.js 20 o más nuevo.

```
npm install
npm run build
```

La página compilada queda en `teardown-out/dist/crux-live.html`. El código del motor está en `sims/crux-shared/`:

| Archivo | Qué hace |
|---|---|
| `kin.js` | Los números: biela-manivela, válvulas, presión en la cámara, par, potencia y relaciones de la caja. |
| `engine.js` | La geometría 3D de cada pieza y el despiece. |
| `stage.js` | Estudio, luces, sombras y posprocesado. |
| `console.js` | La interfaz: paneles, gráficas, botones y etiquetas. |
| `live.js` | Controles, cámaras, sonido y recorrido automático. |

## De dónde salen los datos

- **Manual del propietario YD110D-4** (BY4-F8199-S0): medidas, compresión, carburador, bujía, aceite y relaciones de la caja.
- **Catálogo de repuestos YD110D-4** (1RBY4-600S1): cada pieza y su cantidad.
- Fotos del motor real como referencia de la forma exterior.

El resumen de los datos está en [`DATOS.md`](DATOS.md). Los PDF originales **no** se incluyen porque son propiedad de Yamaha.

**Valores estimados:** el largo de la biela, la alzada y los tiempos de las válvulas, la inclinación del cilindro, la potencia y el par no vienen en esos documentos. Son aproximaciones y aparecen marcados como "aprox." en el simulador. Los colores blanco y naranja son una estética de exhibición, no los del motor real.

## Créditos

- Construido sobre [Teardown](https://github.com/elvarofficial/teardown) (MIT), que a su vez usa [claude-motion](https://github.com/whaleyxbt/claude-motion) (MIT): el kit de ejecución, el estudio 3D y el sistema de compilación.
- [three.js](https://threejs.org) (MIT).
- Tipografías Inter y JetBrains Mono (SIL Open Font License).

## Aviso

Proyecto educativo independiente. **No está afiliado ni respaldado por Yamaha Motor Co., Ltd.** "Yamaha" y "Crux" son marcas de sus respectivos dueños y se usan solo para identificar el motor que se simula. No uses este simulador como manual de reparación: para trabajar en un motor real consulta el manual de servicio oficial.

## Licencia

MIT. Mira [`LICENSE`](LICENSE).
