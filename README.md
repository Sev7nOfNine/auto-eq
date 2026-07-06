# auto-eq

Analyseur de fréquences sonores et égaliseur automatique piloté par profils utilisateur.

## Concept

L'utilisateur choisit un profil (Rock, Jazz, Classique, Voix, etc.) qui définit une **signature fréquentielle** — une courbe cible de gains par bande. L'application analyse le spectre audio en temps réel et ajuste dynamiquement l'égaliseur pour faire correspondre le signal entrant à la signature choisie.

## Exemples de profils

| Profil | Basses | Médiums | Aigus |
|--------|--------|---------|-------|
| Rock   | Lourd  | Léger   | Ultra léger |
| Jazz   | Léger  | Neutre  | Léger |
| Voix   | Coupé   | Présent | Léger |
| Électro | Lourd | Creusé | Fort |

## Architecture envisagée

- **Capture audio** — WASAPI (Windows) / PulseAudio (Linux)
- **Analyse spectrale** — FFT en temps réel par bandes (32, 64 ou 128 bandes)
- **Moteur d'égalisation** — Filtres IIR ou FIR paramétriques
- **Profils** — Fichiers YAML/JSON décrivant la courbe cible par bande
- **Interface** — CLI + GUI légère (Tauri ou PySide)

## État

Projet initié le 6 juillet 2026. En phase de conception.
