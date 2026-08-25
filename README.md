# 🚀 Git Shell Hausaufgabe

<div align="center">

![Shell Script](https://img.shields.io/badge/Shell-Bash-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

**Hausaufgabe zu Git-Branches, Merge, Rebase und einem Bash-Support-Tool**

[📋 Thema](#-thema) • [⚙️ Installation](#-installation) • [📖 Verwendung](#-verwendung) • [🔧 Git-Befehle](#-verwendete-git-befehle) • [❓ FAQ](#-häufig-gestellte-fragen)

</div>

---

## 📋 Thema

Dieses Repository enthält ein kleines **Bash-Skript für einfache Aufgaben im IT-Support**. Das Skript begrüßt den Benutzer mit seinem Namen und bietet ein interaktives Menü, mit dem folgende Systeminformationen angezeigt werden können:

- 📊 Systemauslastung und Speichernutzung
- 👥 Aktive Benutzer im System
- 📅 Systemzeitinformationen

Es ist eine praktische Übung zu den folgenden Git-Konzepten:
- 🌿 Branches erstellen und wechseln
- 🔀 Merging von Branches
- 📝 Rebase-Operationen
- ⚠️ Merge-Konflikte verstehen und lösen

---

## ⚙️ Installation

### Voraussetzungen
- Bash Shell
- Git installiert
- Grundlegende Terminalkenntnis

### Schritte

1. **Repository klonen:**
```bash
git clone https://github.com/harry0203vn/git-shell-hausaufgabe.git
cd git-shell-hausaufgabe
```

2. **Skript ausführbar machen:**
```bash
chmod +x support_tool.sh
```

---

## 📖 Verwendung

### Basis-Ausführung
```bash
./support_tool.sh
```

### Ablauf
1. Das Skript fragt nach Ihrem **Namen** 👤
2. Es begrüßt Sie persönlich 👋
3. Ein **Menü mit 3 Optionen** wird angezeigt:
   - **Option 1**: Systemauslastung anzeigen
   - **Option 2**: Aktive Benutzer anzeigen
   - **Option 3**: Systemzeit anzeigen

### Beispiel
```
🔧 IT-Support Tool
━━━━━━━━━━━━━━━━━━━━━
Bitte geben Sie Ihren Namen ein: Max
Hallo, Max! 👋

Bitte wählen Sie eine Option:
1) Systemauslastung
2) Aktive Benutzer
3) Systemzeit
4) Beenden

Ihre Wahl: 1
```

### Hinweise
- ✅ Gültige Auswahlmöglichkeiten: `1`, `2`, `3`, `4`
- ❌ Andere Eingaben führen zu einer Fehlermeldung
- 🔁 Nach jeder Operation können Sie eine neue Aktion wählen

---

## 🔧 Verwendete Git-Befehle

| Befehl | Beschreibung |
|--------|-------------|
| `git clone` | 📥 Repository auf den lokalen Rechner kopieren |
| `git status` | 🔍 Aktuellen Zustand des Arbeitsverzeichnisses prüfen |
| `git add` | ➕ Änderungen für einen Commit vormerken |
| `git commit` | 💾 Einen neuen Stand in der Historie speichern |
| `git push` | 🚀 Commits und Branches zu GitHub hochladen |
| `git pull` | ⬇️ Änderungen von GitHub herunterladen |
| `git branch` | 🌿 Branches anzeigen und verwalten |
| `git checkout` | 🔄 Zwischen Branches wechseln oder neue erstellen |
| `git merge` | 🔀 Änderungen eines Branches zusammenführen |
| `git rebase` | 📝 Commits auf neuen Ausgangspunkt setzen |

---

## ❓ Häufig Gestellte Fragen

### 1. Was ist ein Merge-Konflikt?

Ein **Merge-Konflikt** entsteht, wenn Git Änderungen aus verschiedenen Branches nicht automatisch zusammenführen kann. Git hält den Merge an und verlangt, dass ein Mensch entscheidet, welche Versionen behalten oder kombiniert werden sollen.

### 2. Warum entsteht ein Merge-Konflikt bei gleichen Änderungen in derselben Datei?

Wenn zwei Branches **dieselben Zeilen unterschiedlich verändern**, kann Git nicht erkennen, welche Änderung korrekt ist. Beide Versionen sind aus Sicht von Git gültig → manuelle Entscheidung notwendig.

### 3. Warum gab es in dieser Aufgabe keinen Merge-Konflikt?

Die Branches wurden in der vorgegebenen Reihenfolge erstellt und zuerst in `master` gemergt. Jeder neue Branch basierte auf dem aktuellen Stand von `master`, sodass keine widersprechenden Änderungen entstanden.

### 4. Wie zeigt Git einen Merge-Konflikt an?

Git fügt spezielle **Konfliktmarkierungen** in die betroffene Datei ein:

```
<<<<<<< HEAD
Version aus aktuellem Branch
=======
Version aus zusammenzuführendem Branch
>>>>>>> branch-name
```

### 5. Schritte zur Lösung eines Merge-Konflikts

1. 📂 Betroffene Dateien öffnen
2. 🤔 Entscheiden: welche Änderungen behalten/kombinieren?
3. ✂️ Konfliktmarkierungen entfernen
4. ✅ Änderungen testen
5. 📝 Als gelöst markieren: `git add <datei>`
6. 💾 Merge-Commit erstellen: `git commit`

### 6. Warum nach Konfliktlösung nochmal testen?

Beim manuellen Zusammenführen können versehentlich:
- Zeilen gelöscht werden ❌
- Duplikate entstehen ❌
- Logik beschädigt werden ❌

Ein erneuter Test sichert die Funktionalität. ✅

### 7. Was macht `git merge`?

`git merge` führt die Änderungen eines Branches in den aktuell ausgecheckten Branch ein. Bei neuen Commits in beiden Branches erstellt Git automatisch einen **Merge-Commit**.

```bash
git checkout master
git merge feature-branch
```

### 8. Was macht `git rebase`?

`git rebase` setzt die Commits eines Branches auf einen **neuen Ausgangspunkt**. Die betroffenen Commits werden neu geschrieben und erhalten neue Commit-IDs.

```bash
git checkout feature-branch
git rebase master
```

### 9. Unterschied zwischen `merge` und `rebase`

| Aspekt | Merge | Rebase |
|--------|-------|--------|
| 📊 Historie | Verzweigungen bleiben sichtbar | Lineare Historie |
| 💾 Commits | Merge-Commit wird erstellt | Commits werden umgeschrieben |
| 🔍 Lesbarkeit | Zeigt wann Branch gemergt wurde | Saubere, lineare Abfolge |
| ⚠️ Risiko | Niedriger | Höher bei geteilten Branches |
| 👥 Team | Sicherer für Zusammenarbeit | Besser für lokale Commits |

### 10. Warum ist `merge` für die Sichtbarkeit besser?

Ein **Merge-Commit** dokumentiert ausdrücklich, wann und wie zwei Branches zusammengeführt wurden. Die Verzweigung bleibt in der Git-Historie sichtbar.

### 11. Warum wirkt `rebase` sauberer?

Durch Rebase werden Commits **hintereinander auf eine Linie** gesetzt. Die Historie enthält weniger zusätzliche Merge-Commits und lässt sich leichter von oben nach unten lesen.

### 12. Vorsicht bei `rebase` mit geteilten Branches!

Rebase verändert bestehende Commits und ihre IDs. Wenn andere bereits darauf weitergearbeitet haben:
- 🔀 Doppelte Commits entstehen
- ⚠️ Schwierige Konflikte
- 🔐 Erzwungener Push nötig → potenziell gefährlich

**Regel: Nur auf lokalen, nicht geteilten Branches verwenden!**

### 13. Wann würde ich `merge` verwenden?

✅ `merge` verwenden bei:
- 👥 Geteilten Branches
- 📚 Entwicklung, wo Historie wichtig ist
- 🤝 Team-Zusammenarbeit
- 🔒 Remote Branches

### 14. Wann ist `rebase` sinnvoll?

✅ `rebase` sinnvoll bei:
- 🔐 Lokalen, noch nicht geteilten Branches
- 📋 Vor dem Veröffentlichung
- 🧹 Saubere lineare Historie gewünscht
- 🎯 Feature-Branches auf aktuellen Stand bringen

---

## 📁 Projektstruktur

```
git-shell-hausaufgabe/
├── support_tool.sh      # 🔧 Hauptskript
├── README.md            # 📖 Diese Datei
└── .gitignore           # 🚫 Ignorierte Dateien
```

---

## 🎯 Lernziele

Nach dieser Hausaufgabe verstehen Sie:

- ✅ Wie Git Branches funktionieren
- ✅ Unterschiede zwischen `merge` und `rebase`
- ✅ Wie Merge-Konflikte entstehen und gelöst werden
- ✅ Best Practices für Zusammenarbeit
- ✅ Praktische Bash-Programmierung

---

## 💡 Tipps & Best Practices

### Allgemein
- 🌿 Verwenden Sie aussagekräftige Branch-Namen: `feature/feature-name`, `bugfix/issue-name`
- 📝 Schreiben Sie aussagekräftige Commit-Messages
- 🔍 Nutzen Sie `git log` um die Historie zu verstehen

### Bei Merge-Konflikten
- 🧠 Verstehen Sie den Konflikt vollständig
- 💬 Kommunizieren Sie mit Ihrem Team
- 🧪 Testen Sie gründlich nach der Lösung

### Rebase
- ⚠️ **Niemals auf öffentlichen/geteilten Branches rebasen!**
- 🔐 Nur auf lokalen Entwicklungs-Branches verwenden
- 📌 Stellen Sie sicher, dass niemand anderes auf den Commits arbeitet

---

## 🔗 Hilfreiche Ressourcen

- [Git Dokumentation](https://git-scm.com/doc) - Offizielle Git Docs
- [GitHub Guides](https://guides.github.com/) - Einführungen
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials) - Detaillierte Tutorials

---

## 📝 Lizenz

Dieses Projekt steht unter der MIT-Lizenz - siehe [LICENSE](LICENSE) für Details.

---

<div align="center">

**Erstellt von:** harry0203vn  
**Letztes Update:** 2026-08-25  
**Status:** ✅ Aktiv

⭐ Wenn dieses Projekt hilfreich war, geben Sie gerne einen Star!

</div>
