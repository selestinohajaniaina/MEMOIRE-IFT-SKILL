# SKILL de rédaction des mémoires IFT Mahajanga

Ce `skill` permet aux étudiants de l’IFT Mahajanga de préparer leur mémoire avec l’aide d’un assistant IA, en suivant les consignes de présentation de l’établissement.

Il aide à organiser les parties du mémoire, à rédiger les chapitres, à améliorer les phrases et à vérifier la présentation du document.


## 1. Ce dont vous avez besoin

Pour commencer, vous avez simplement besoin :

- D’un ordinateur.
- D’un dossier contenant votre mémoire et les documents de votre projet.
- D’un agent IA déjà installé sur votre ordinateur et capable d’accéder au dossier de votre mémoire.

Si vous n’avez pas encore installé d’agent IA, choisissez l’un des agents ci-dessous et suivez les instructions d’installation de sa documentation officielle pour votre système d’exploitation.

- Codex (OpenAI) - [https://learn.chatgpt.com/docs/cli](https://learn.chatgpt.com/docs/cli)
- Claude Code (Anthropic) - [https://code.claude.com/docs/en/quickstart#step-1-install-claude-code](https://code.claude.com/docs/en/quickstart#step-1-install-claude-code)
- OpenCode - [https://opencode.ai/docs/](https://opencode.ai/docs/)
- Qwen Code - [https://qwenlm.github.io/qwen-code-docs/en/blog/quickstart/getting-started/](https://qwenlm.github.io/qwen-code-docs/en/blog/quickstart/getting-started/)
- GitHub Copilot CLI - [https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
- Cursor Agent (CLI) - [https://cursor.com/docs/cli/overview](https://cursor.com/docs/cli/overview)
- Google Antigravity - [https://antigravity.google/download](https://antigravity.google/download)
- Kiro - [https://kiro.dev/docs/getting-started/installation/](https://kiro.dev/docs/getting-started/installation/)
- Devin Desktop - [https://devin.ai/download](https://devin.ai/download)
- Cline - [https://docs.cline.bot/getting-started/installing-cline](https://docs.cline.bot/getting-started/installing-cline)
- Junie CLI (JetBrains) - [https://junie.jetbrains.com/docs/junie-cli.html](https://junie.jetbrains.com/docs/junie-cli.html)
- Goose - [https://github.com/aaif-goose/goose/blob/main/documentation/docs/quickstart.md](https://github.com/aaif-goose/goose/blob/main/documentation/docs/quickstart.md)
- Aider - [https://aider.chat/docs/install.html](https://aider.chat/docs/install.html)

Vous n’avez pas besoin de savoir programmer pour utiliser ce guide.

## 2. Télécharger le fichier SKILL.md

Sur la page GitHub du projet :

1. Cliquez sur le fichier `SKILL.md`.
2. Cliquez sur le bouton de téléchargement du fichier.
3. Enregistrez le fichier sur votre ordinateur.

Le fichier doit conserver son nom exact : `SKILL.md`.

Il contient les consignes que l’assistant IA doit suivre pour vous aider à rédiger votre mémoire.

## 3. Placer le fichier dans votre dossier de mémoire

Copiez le fichier `SKILL.md` dans le même dossier que votre mémoire.

Par exemple, si votre mémoire se trouve dans un dossier appelé « Mon mémoire », vous devez obtenir :

<box border radius="lg" padding={3} gap={1}>
  <row align="center" gap={2}>
    <icon name="folder" color="secondary"/>
    **Mon mémoire**
  </row>
  <box padding={{left:4}} gap={1}>
    <row align="center" gap={2}>
      <icon name="file-text" color="secondary"/>
      Mon-memoire.docx
    </row>
    <row align="center" gap={2}>
      <icon name="file-text" color="secondary"/>
      Informations-projet.txt
    </row>
    <row align="center" gap={2}>
      <icon name="file-code" color="secondary"/>
      **SKILL.md**
    </row>
  </box>
</box>

Les fichiers de mémoire et d’informations du projet sont des exemples : utilisez vos propres documents.

Il n’est pas nécessaire de créer un autre dossier ni de télécharger le guide original pour utiliser les instructions contenues dans `SKILL.md`.

## 4. Demander à l’assistant IA de suivre le guide

Ouvrez votre assistant IA dans le dossier de votre mémoire. Demandez-lui ensuite de lire le fichier `SKILL.md` avant de commencer.

Exemple de demande :

> Lis le fichier SKILL.md présent dans ce dossier et applique ses instructions à mon mémoire.
>
> Je prépare un mémoire de projet de 5e année en informatique à l’IFT Mahajanga.
>
> Aide-moi à préparer un plan détaillé conforme au guide. Utilise les informations de mon projet et n’invente aucune donnée.

Avec Codex, vous pouvez également invoquer le skill avec `$memoire-ift` lorsqu’il est installé dans un emplacement reconnu par Codex.

## 5. Exemples de demandes

### Rédiger une partie du mémoire

> Lis le fichier SKILL.md et rédige la première partie de mon mémoire à partir des informations disponibles dans mon dossier. Utilise un français simple, naturel et académique. N’invente aucune information.

### Corriger un chapitre

> Lis le fichier SKILL.md et corrige le chapitre 2 de mon mémoire. Améliore la grammaire, la syntaxe et la fluidité des phrases sans modifier le sens ni les informations techniques.

### Vérifier la conformité du mémoire

> Lis le fichier SKILL.md et vérifie mon mémoire selon les règles de l’IFT Mahajanga. Indique les éléments non conformes et les corrections à effectuer.

### Préparer la soutenance

> Lis le fichier SKILL.md et prépare un plan de soutenance à partir de mon mémoire. Utilise des phrases simples que je peux facilement expliquer devant le jury.

## 6. Ce que le guide peut vérifier

Le fichier `SKILL.md` contient notamment des instructions concernant :

- Le plan et les différentes parties du mémoire.
- La présentation des titres et des sous-titres.
- La police, les marges et l’interligne.
- La pagination.
- Le sommaire et la table des matières.
- Les illustrations, tableaux et annexes.
- Le glossaire, la bibliographie et la webographie.
- Le style de rédaction.

L’assistant peut vous aider à préparer ces éléments et à vérifier leur conformité, à condition qu’il puisse lire les documents concernés.

## 7. Conseils importants

- Indiquez toujours votre niveau d’études et le type de mémoire que vous préparez.
- Fournissez les informations réelles de votre projet : sujet, objectifs, entreprise, méthodes, résultats et sources.
- Relisez les textes proposés et corrigez les informations inexactes.
- N’acceptez pas les références ou les résultats inventés par l’assistant.
- Vérifiez la mise en page et la pagination dans votre document final.
- Faites valider votre mémoire par votre encadreur pédagogique avant le dépôt.

Le guide aide à produire un texte naturel et compréhensible. Il ne garantit pas qu’un texte sera considéré comme humain par un détecteur d’IA.

## 8. À propos du guide

Ce projet s’appuie sur le *Guide de présentation du mémoire*, IFT Mahajanga, août 2018.

Il s’agit d’un outil indépendant d’assistance à la rédaction. Les consignes officielles de l’établissement et les recommandations de l’encadreur restent prioritaires, notamment si des règles plus récentes ont été adoptées.
