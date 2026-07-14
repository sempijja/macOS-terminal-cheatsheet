# 🎨 Text Formatting & Fun Tricks

Make your terminal speak, format outputs, or create stylized visual banners.

---

## 🗣️ Text-To-Speech (say)

| Command | Action |
| :--- | :--- |
| `say "System override complete."` | Make your Mac speak text out loud using the default system voice. |
| `say -v Novelty "Hello Charz"` | Make your Mac speak using a specific high-quality/novelty voice. |
| `say -o output.aac "Text to save"` | Record spoken text directly into an audio file. |

---

## 💅 Styling & Tools

### Print text inside a bold, bright blue background block banner
```bash
printf "\e[1;44;37m  TRITON  \e[0m\n"
```

### Download a file or image from the web
```bash
curl -O https://google.com
```

### Watch Star Wars in your terminal via Telnet (IPv4 only)
```bash
telehack starwars
```
*(Alternative fun: `nc telehack.com 80` then type `starwars`)*
