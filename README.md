# WI-BTK — WI Basic Tools Kit

**WI-BTK** es una suite modular de herramientas de escritorio para **Windows y Linux**. Reúne utilidades de captura, multimedia, automatización, productividad, sistema y conectividad en una sola aplicación base.

## Una aplicación base, solo las herramientas que necesitas

WI-BTK está evolucionando hacia un modelo modular:

- Instala únicamente el núcleo de WI-BTK.
- Explora un catálogo de módulos desde el panel integrado.
- Descarga e instala cada herramienta bajo demanda.
- Actualiza o desinstala módulos individualmente.
- Consulta compatibilidad, tamaño de descarga, espacio requerido y permisos antes de instalar.
- Mantén los módulos opcionales separados del núcleo para reducir el tamaño inicial y el consumo de recursos.

**El catálogo e instalador modular todavía están planificados; no están implementados en la versión actual.** Actualmente, los módulos existentes forman parte del mismo paquete de la aplicación y algunos se inicializan desde el proceso principal.

## Módulos actuales

Captura, grabación, color, cámara, pizarra, visor, autoclicker, remapeo de botones, calculadora, reloj, notas, tasas, clima, traductor, booster, info de sistema, widgets, dimmer, dispositivos, speed test y remoto.

## Plataformas

Windows 10/11 (x64) y Linux (Debian/Ubuntu, Arch, AppImage). Electron + TypeScript. Sin telemetría, sin cuenta, 100% local.

## Desarrollo

```bash
git clone https://github.com/wiarch/wi-btk.git
cd wi-btk
npm install
npm run dev
```

Landing:

```bash
cd landing
npm install
npm run web
```

## Licencia

MIT
