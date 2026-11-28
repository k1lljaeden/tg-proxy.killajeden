# tg-proxy.killjaeden

![Version](https://img.shields.io/badge/version-2.0-brightgreen)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
![License](https://img.shields.io/badge/license-MIT-orange)

**Telegram MTProto WebSocket Proxy** — обход блокировок Telegram в России.

---

## 📌 Описание

**Killjaeden Proxy** — это локальный прокси-сервер, который позволяет обходить блокировку Telegram в России. 

Начиная с версии 2.0, проект полностью переведен на графический интерфейс (GUI) на базе C# / WPF. Старый консольный скрипт больше не требуется.

Принцип работы:
- Преобразует MTProto-трафик Telegram в WebSocket (WSS) через Cloudflare.
- Использует динамически подгружаемые Cloudflare-домены для обхода DPI.
- Не требует VPN, дополнительных настроек или платных сервисов.

---

## 📥 Установка

### Способ 1: Скачать готовую программу (рекомендуется)

1. Перейди в раздел **[Releases](https://github.com/k1lljaeden/tg-proxy.killajeden/releases/tag/v2.0.0)**.
2. Скачай архив `Killjaeden_Proxy_v2.0.zip` из последнего релиза.
3. Распакуй архив в любую удобную папку.
4. Запусти исполняемый файл `.exe`.

### Способ 2: Собрать из исходников (для разработчиков)

Для сборки потребуется Visual Studio с установленным компонентом ".NET Desktop Development".

```bash
git clone https://github.com/k1lijaeden/tg-proxy.killjaeden.git
cd tg-proxy.killjaeden
dotnet build -c Release
