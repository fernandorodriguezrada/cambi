<p align="center">
  <img src="docs/assets/banner.png" alt="CAMBI — Tasas BCV, P2P, Conversor y Pago Móvil" width="100%">
</p>

<p align="center">
  <a href="https://cambibak.rf.gd/">Demo en vivo</a> ·
  <a href="#vistas-de-la-aplicación">Vistas</a> ·
  <a href="#funcionalidades">Funcionalidades</a> ·
  <a href="#instalación-local">Instalación</a> ·
  <a href="#identidad-visual">Identidad visual</a>
</p>

---

## Vistas de la aplicación

### Escritorio (Modo Claro y Modo Oscuro)

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/assets/screenshot-desktop-light.png" alt="CAMBI escritorio modo claro">
      <p align="center"><sub>Escritorio · Modo Claro</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/assets/screenshot-desktop-dark.png" alt="CAMBI escritorio modo oscuro">
      <p align="center"><sub>Escritorio · Modo Oscuro</sub></p>
    </td>
  </tr>
</table>

### Móvil PWA

<table>
  <tr>
    <td width="25%" valign="top">
      <img src="docs/assets/screenshot-mobile-rates.png" alt="CAMBI móvil tasas BCV y P2P">
      <p align="center"><sub>Tasas BCV &amp; P2P</sub></p>
    </td>
    <td width="25%" valign="top">
      <img src="docs/assets/screenshot-mobile-calculator.png" alt="CAMBI móvil calculadora aritmética">
      <p align="center"><sub>Calculadora</sub></p>
    </td>
    <td width="25%" valign="top">
      <img src="docs/assets/screenshot-mobile-pagomovil.png" alt="CAMBI móvil gestor de Pago Móvil">
      <p align="center"><sub>Pago Móvil (21 bancos)</sub></p>
    </td>
    <td width="25%" valign="top">
      <img src="docs/assets/screenshot-mobile-settings.png" alt="CAMBI móvil ajustes y temas Material You">
      <p align="center"><sub>Ajustes &amp; Temas</sub></p>
    </td>
  </tr>
</table>

## Funcionalidades

### Tasas oficiales y mercado P2P
- **BCV oficial (`api.php`, `cron.php`):** USD y EUR con caché JSON de 30 minutos (`cache.json`) y respaldo ante caídas del portal del BCV.
- **Mercado P2P (`p2p_cache.json`):** Binance USDT, Binance USDC y OKX USDT con copiado en un toque.
- **Historial (`history_tab.php`, `history.json`):** registro cronológico de variaciones de las tasas oficiales.

### Conversor y calculadora aritmética
- Evaluación en vivo de expresiones (`+`, `-`, `*`, `/`) con vista previa de subtotal.
- Conversión bidireccional instantánea entre `USD / EUR / USDT / USDC` y `VES`.
- Cursor interactivo táctil y soporte de teclado para editar cifras en cualquier posición.

### Gestor de Pago Móvil offline (`localStorage`)
- **Privacidad local-first:** las cuentas bancarias nunca se envían al servidor; se almacenan exclusivamente en el dispositivo.
- **21 bancos venezolanos** con logotipos dedicados (`public/banks/`) y marca Suiche 7B.
- **QR offline completo:** generación de QR propio (`qrcode.min.js`) e importación/escaneo de capturas "Mi QR" de bancos (`jsqr.min.js`).
- **Formatos de copiado configurables:** *Simple*, *Completo* y *Compacto* con vista previa en ajustes.
- **Respaldo portátil:** exportación e importación de cuentas en JSON.

### Experiencia PWA y personalización
- Modo Claro / Oscuro con sincronización de `meta[name="theme-color"]`.
- **4 acentos dinámicos Material You:** Magic Mint, Baby Blue, Mauve y Cotton Candy.
- Pestaña inicial y tasa por defecto configurables, vibración háptica opcional e indicador de conectividad.

## Stack técnico

- **Backend:** PHP 8.4+ sin base de datos (persistencia de caché en JSON plano: `cache.json`, `p2p_cache.json`, `history.json`).
- **Frontend:** JavaScript ES6+ vanilla, CSS3 con custom properties, Service Worker (`sw.js`) y `manifest.json`.
- **Librerías locales:** `qrcode.min.js`, `jsqr.min.js`, `Material Symbols Rounded` (`.woff2` local).

## Instalación local

### Con servidor embebido de PHP

```bash
git clone https://github.com/fernandorodriguezrada/cambi.git
cd cambi
php -S 127.0.0.1:8000
```

Abre `http://127.0.0.1:8000`. Los archivos `cache.json`, `p2p_cache.json` e `history.json` permiten arrancar de inmediato incluso sin conexión.

### Con DDEV

```bash
ddev start
ddev launch
```

### Flujo de ramas

- `main`: versión estable lista para producción.
- `dev`: rama de desarrollo activo.

## Identidad visual

<p align="center">
  <img src="docs/assets/palette.png" alt="Paleta oficial de CAMBI" width="100%">
</p>

- **Acentos de mercado:** Binance `#F3BA2F` / `#B88200` · OKX `#FFFFFF` / `#121212`.
- **Tipografía:** `Google Sans` / `Product Sans` (UI) e `Inter` 800/900 (wordmark).
