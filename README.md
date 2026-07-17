# 🌐 WebView Kotlin

![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

> 📱 Um aplicativo Android minimalista que funciona como um navegador WebView, desenvolvido em Kotlin. Perfeito para transformar qualquer site em um aplicativo mobile com poucos cliques.

---

## ✨ Funcionalidades

- ⚡ **Carregamento rápido** de qualquer site (HTTP/HTTPS)
- 🔒 **Navegação interna** – links abrem dentro do app, sem chamar o navegador externo
- 🧠 **Suporte completo a JavaScript** e `localStorage`
- 🔄 **Persistência de estado** – mantém a página ao girar a tela ou minimizar o app
- 📱 **Interface limpa** – sem botões extras, apenas a página web em tela cheia

---

## 🛠️ Tecnologias utilizadas

- **Kotlin** – linguagem moderna e concisa
- **Android SDK** – com o componente `WebView`
- **AndroidX** – bibliotecas de suporte do Android

---

## 🚀 Como usar

1. **Clone o repositório**
   ``` bash
   git clone https://github.com/JorgeALDev/WebView-Kotlin.git
   
2. Abra no Android Studio (versão Hedgehog ou superior)

3. Personalize a URL
No arquivo MainActivity.kt, localize a linha:
webview.loadUrl("https://www.exemplo.com") //Substitua pela sua URL

E coloque o endereço do site que você quer exibir:
webview.loadUrl("https://www.meusite.com.br")

4. Execute o app no emulador ou em um dispositivo físico


## 📂 Estrutura do projeto

Mobile Web View (Base)/
├── app/
│   └── src/main/
│       ├── java/com/mobilewebviewbase/
│       │   └── MainActivity.kt       # Lógica principal
│       ├── res/layout/
│       │   └── activity_main.xml     # Layout da WebView
│       └── AndroidManifest.xml       # Permissão de Internet
├── build.gradle.kts                   # Configuração do projeto
└── README.md                          # Este arquivo

## 📄 Licença
Distribuído sob a licença MIT. Sinta-se à vontade para usar, modificar e compartilhar!

## 👨‍💻 Autor
Jorge Araújo 