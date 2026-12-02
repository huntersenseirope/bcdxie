> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

🛡️ Escudo Digital

A **free** tool for spotting **warning signs** of digital scams in messages, links, and screenshots. It is designed for older adults and people with limited tech skills.

🌐 **Try it here:** https://emanuelapp23.github.io/ESCUDO-DIGITAL/

> ⚠️ **Escudo Digital cannot guarantee that something is safe.** It only looks for known warning signs. Finding none **does not mean** that a message, link, or image is trustworthy. If in doubt: don't click, don't share data, and verify through official channels.

---

## What does it do?

| Feature | What it checks |
|---|---|
| 💬 **Check a message** | Looks for typical scam warning signs in a text: urgency, threats of blocking, requests for passwords or codes, prizes, transfers, "mom, I changed my number," requests to install programs, among others. |
| 🔗 **Check a link** | Analyzes **how the link is written**: link shorteners, numeric addresses, names that imitate brands (for example `mercadol1bre.com`), unusual endings, hidden `@` signs, and more. It shows where the site really leads. |
| 📷 **Check a screenshot** | Reads the text in an image with OCR and runs it through the message analyzer. The text that was read can be corrected before it is reviewed. |
| 🆘 **I already clicked** | A step-by-step guide to what to do, in order, if you already clicked, shared data, or made a payment. |
| 📚 **Learn** | Basic tips and a practice activity with 8 made-up messages (“scam or real message?”). |
| 📋 **Copy summary** | Generates a summary of the analysis (without the original message) to show to someone you trust. |

## Project principles

- **Zero cost:** no servers of its own, no paid APIs, and no subscriptions.
- **Privacy:** analysis happens in the person's browser. Messages and links are not sent to any server, and the page does not store data.
- **Honesty:** it never claims that something is safe. Results always explain *why* a signal was flagged and remind users of its limitations.
- **Accessibility:** large text, strong contrast, large buttons, low brightness, and alert levels with a written label, not just color.

## Known limitations

- The rules are written **by hand** based on common scam patterns. They may miss new scams or flag legitimate messages.
- The link analyzer **does not visit** the page or compare it with lists of dangerous sites: it only checks the form of the link.
- The list of brands and organizations is short and should be verified and expanded.
- OCR can make mistakes with small print, dark backgrounds, or blurry images.
- A screenshot has more information than its text (sender number, appearance of the message). This tool only analyzes the text.
- The "I already clicked" guide brings together general steps and **does not replace** advice from a bank or a professional. Before using it as an official guide, it should be reviewed with the relevant entities.
- The practice messages are **made up**.

## How it is built

A static site with HTML, CSS, and JavaScript, with no frameworks or build steps.

```
escudo-digital/
├── index.html
├── css/
│   └── estilos.css
├── img/                       (logos)
└── js/
    ├── analizador-mensajes.js
    ├── analizador-enlaces.js
    ├── analizador-capturas.js
    ├── simulacro.js
    └── copiar-resumen.js
```

## How to test it on your computer

1. Download or clone the repository.
2. Abrilo con [Visual Studio Code](https://code.visualstudio.com/) y la extensión **Live Server**.
3. Clic derecho sobre `index.html` → **Open with Live Server**.

La lectura de capturas necesita servir la página con `http://` o `https://` (por eso Live Server), no abrir el archivo con doble clic.

## Cómo mejorar las reglas

- **Mensajes:** en `js/analizador-mensajes.js`, copiá un bloque dentro de `REGLAS_MENSAJES` y cambiá su título, explicación, peso y patrón. Los patrones se escriben **sin tildes ni ñ**.
- **Enlaces:** en `js/analizador-enlaces.js`, la lista `MARCAS` define qué dominios son oficiales y las reglas se agregan en `REGLAS_ENLACES`.
- **Práctica:** en `js/simulacro.js`, la lista `MENSAJES` admite nuevos casos. Si agregás estafas reales, quitá antes todo dato personal.

## Servicios externos

La lectura de capturas usa [Tesseract.js](https://github.com/naptha/tesseract.js), una librería de OCR gratuita y de código abierto. La librería y los datos del idioma se descargan desde un CDN la primera vez que se usa esa función. **La imagen en sí no se sube a ningún servidor.**

## Autor

Creado por **Emanuel Larrauri**.

## Licencia

Todavía no se eligió una licencia. Hasta entonces, todos los derechos están reservados por el autor. Si querés que otras personas puedan reutilizar o adaptar el proyecto, conviene agregar una licencia (por ejemplo, desde la opción "Add file → Create new file → LICENSE" de GitHub).


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
