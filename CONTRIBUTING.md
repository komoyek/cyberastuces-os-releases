# Contribuer à Cyberastuces OS (Licence Libre GNU GPLv3)

Merci de votre intérêt pour **Cyberastuces OS** ! Ce projet est distribué sous licence libre **GNU GPL v3.0** afin que la communauté puisse l'auditer, l'améliorer, le traduire et l'enrichir continuellement.

- **Portail & Forum Communautaire** : https://cyberastucesos.42web.io/community
- **GitHub Discussions (Idées & Entraide)** : https://github.com/komoyek/cyberastuces-os-releases/discussions
- **GitHub Issues (Bugs & Compatibilité)** : https://github.com/komoyek/cyberastuces-os-releases/issues
- **Miroir Releases & ISO** : https://github.com/komoyek/cyberastuces-os-releases/releases

---

## 5 façons concrètes de contribuer

1. **Tester l'ISO Live sur votre matériel**
   - Testez les 4 modes GRUB/Syslinux (*Standard RAM*, *Compatible GPU `nomodeset`*, *Tor Intégral `nftables`*, *Persistance LUKS*).
   - Partagez votre rapport matériel (modèle PC, GPU, puce Wi-Fi/Bluetooth) via le template **Rapport de Compatibilité Matérielle** sur GitHub Issues ou sur `/community`.

2. **Proposer et voter pour les améliorations**
   - Soumettez vos idées sur le **Hub Communautaire** (`https://cyberastucesos.42web.io/community`) ou dans **GitHub Discussions**.
   - Votez (`+1`) sur les propositions existantes pour orienter directement la roadmap des versions `v6.1`, `v6.2`, etc.

3. **Créer des règles YAML ou des plugins Python**
   - Ajoutez des signatures déclaratives de conformité dans `rules/templates/` (format YAML).
   - Développez de nouveaux modules défensifs ou d'audit dans `plugins/` en respectant la garde-fou de périmètre (`core/scope_manager.py`).

4. **Améliorer la documentation & les traductions (FR / EN)**
   - Enrichissez les guides dans `docs/` et les traductions dans `i18n/`.
   - Signalez toute imprécision dans les procédures Ventoy, Rufus, LUKS ou VirtualBox.

5. **Remonter les bugs & vulnérabilités**
   - Pour un bug fonctionnel : ouvrez une issue avec le template **Bug Report**.
   - Pour une faille de sécurité critique : consultez [SECURITY.md](SECURITY.md) avant toute divulgation publique.

---

## Workflow technique pour les développeurs

```bash
# 1. Créer une branche dédiée
git checkout -b feat/nom-de-votre-amelioration

# 2. Exécuter la suite de tests automatisés (Pytest)
pytest -q

# 3. Vérifier la propreté des changements (aucun secret, clé API ou fichier temporaire)
git status
git diff
```

### Règles de qualité
- **Tests obligatoires** : toute nouvelle fonctionnalité cœur (`core/` ou `plugins/`) doit être couverte par un test unitaire dans `tests/`.
- **Usage strictement éthique & autorisé** : aucun malware, ransomware, exploit destructif ou outil de contournement illégal n'est accepté.
- **Compatibilité thèmes Dark & Light** : tout composant GUI PySide6 doit utiliser les feuilles QSS sans couleurs sombres codées en dur.
- **Respect du Code de Conduite** : consultez [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
