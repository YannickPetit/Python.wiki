# Documentation du Script

## Importations et Variables Globales

```python
import os
import time
import psutil
import imaplib
import email
from email.header import decode_header
from datetime import datetime, timezone, timedelta
from email.utils import parsedate_tz, mktime_tz
from pywinauto import Desktop
```

Ces lignes importent les bibliothèques nécessaires pour notre script :
- **`os`** : Utilisé pour exécuter des commandes système, comme lancer un programme.
- **`time`** : Utilisé pour ajouter des pauses (delays) dans le script.
- **`psutil`** : Utilisé pour interagir avec les processus système, comme vérifier si un programme est en cours d'exécution.
- **`imaplib`** : Utilisé pour interagir avec les serveurs de mail via le protocole IMAP.
- **`email`** : Utilisé pour manipuler les messages email.
- **`decode_header`** : Utilisé pour décoder les en-têtes d'email.
- **`datetime`, `timezone`, `timedelta`** : Utilisé pour manipuler et formater les dates et heures.
- **`parsedate_tz`, `mktime_tz`** : Utilisé pour parser et manipuler les dates des emails.
- **`pywinauto`** : Utilisé pour interagir avec les fenêtres des applications Windows.

Variables globales pour les informations de connexion IMAP :

```python
username = "yannick.petit@belgacom.net"
password = "s4omyle8"
imap_url = "imap.proximus.be"
```

## Fonctions principales

### Récupérer les e-mails

```python
def get_emails(username, password, imap_url):
    try:
        mail = imaplib.IMAP4_SSL(imap_url)
        mail.login(username, password)
        mail.select("inbox")
        result, data = mail.search(None, 'FROM "cercle-investisseurs@abo1.vauban-editions.com"')
        email_ids = data[0].split()
        emails = []
        for e_id in email_ids:
            result, msg_data = mail.fetch(e_id, '(RFC822)')
            msg = email.message_from_bytes(msg_data[0][1])
            emails.append(msg)
        print(f"Nombre de mails trouvés : {len(emails)}")
        return emails
    except Exception as e:
        print(f"Erreur : {e}")
        return []
```

#### Explications :

- **`mail = imaplib.IMAP4_SSL(imap_url)`** : Se connecte au serveur IMAP en utilisant une connexion SSL sécurisée.
- **`mail.login(username, password)`** : Se connecte au serveur IMAP avec le nom d'utilisateur et le mot de passe fournis.
- **`mail.select("inbox")`** : Sélectionne la boîte de réception.
- **`mail.search(None, 'FROM "cercle-investisseurs@abo1.vauban-editions.com"')`** : Recherche les e-mails provenant d'une adresse spécifique.
- **`email_ids = data[0].split()`** : Divise les résultats de la recherche en identifiants d'emails individuels.
- **`emails.append(msg)`** : Ajoute chaque e-mail récupéré à la liste `emails`.
- **`print(f"Nombre de mails trouvés : {len(emails)}")`** : Affiche le nombre d'e-mails trouvés.

### Décoder le sujet des e-mails

```python
def decode_subject(subject):
    decoded_parts = decode_header(subject)
    decoded_subject = ''
    for part, encoding in decoded_parts:
        if encoding:
            decoded_subject += part.decode(encoding)
        else:
            decoded_subject += part.decode('utf-8') if isinstance(part, bytes) else part
    return decoded_subject
```

#### Explications :

- **`decoded_parts = decode_header(subject)`** : Décode l'en-tête du sujet de l'e-mail.
- **`for part, encoding in decoded_parts:`** : Boucle à travers les parties décodées du sujet.
- **`decoded_subject += part.decode(encoding)`** : Décodage de chaque partie en utilisant l'encodage spécifié.

### Formater la date des e-mails

```python
def format_date(date_str):
    date_tuple = parsedate_tz(date_str)
    if date_tuple:
        timestamp = mktime_tz(date_tuple)
        local_date = datetime.fromtimestamp(timestamp, tz=timezone.utc).astimezone()
        return local_date.strftime('%Y-%m-%d %H:%M:%S')
    return date_str
```

#### Explications :

- **`date_tuple = parsedate_tz(date_str)`** : Parse la chaîne de date en une structure de date.
- **`timestamp = mktime_tz(date_tuple)`** : Convertit la structure de date en un timestamp.
- **`local_date = datetime.fromtimestamp(timestamp, tz=timezone.utc).astimezone()`** : Convertit le timestamp en date locale.

### Vérifier si Thunderbird est en cours d'exécution

```python
def is_thunderbird_running():
    for proc in psutil.process_iter(['pid', 'name']):
        if 'thunderbird' in proc.info['name'].lower():
            return True
    return False
```

#### Explications :

- **`for proc in psutil.process_iter(['pid', 'name']):`** : Boucle à travers les processus en cours.
- **`if 'thunderbird' in proc.info['name'].lower():`** : Vérifie si le nom du processus contient "thunderbird".
- **`return True`** : Retourne `True` si Thunderbird est trouvé.

### Lancer et mettre Thunderbird en avant-plan

```python
def launch_and_focus_thunderbird():
    if not is_thunderbird_running():
        print("Lancement de Thunderbird...")
        os.startfile(r"C:\Program Files\Mozilla Thunderbird\thunderbird.exe")
        time.sleep(10)  # Pause pour s'assurer que Thunderbird est lancé

    print("Sélection de la fenêtre Thunderbird...")
    try:
        app = Desktop(backend="win32")
        thunderbird = app.window(title_re=".*Mozilla Thunderbird.*")
        thunderbird.set_focus()
        print("Fenêtre Thunderbird mise en avant-plan avec succès.")
    except Exception as e:
        print(f"Erreur lors de la mise en avant-plan de Thunderbird : {e}")
```

#### Explications :

- **`if not is_thunderbird_running():`** : Vérifie si Thunderbird n'est pas en cours d'exécution.
- **`os.startfile(r"C:\Program Files\Mozilla Thunderbird\thunderbird.exe")`** : Lance Thunderbird.
- **`time.sleep(10)`** : Pause pour s'assurer que Thunderbird est lancé.
- **`app = Desktop(backend="win32")`** : Initialise `pywinauto` pour interagir avec les fenêtres Windows.
- **`thunderbird.set_focus()`** : Met la fenêtre Thunderbird en avant-plan.

### Fonction principale pour traiter les e-mails

```python
def process_emails():
    # Récupérer les e-mails
    emails = get_emails(username, password, imap_url)

    # Trier les e-mails par date du plus récent au plus vieux
    emails.sort(key=lambda email_msg: parsedate_tz(email_msg['Date']), reverse=True)

    # Afficher les sujets des e-mails récupérés
    if emails:
        for email_msg in emails:
            raw_subject = email_msg['Subject']
            decoded_subject = decode_subject(raw_subject)
            formatted_date = format_date(email_msg['Date'])
            print(f"{formatted_date} - {decoded_subject}")

        # Lancer et mettre Thunderbird en avant-plan
        launch_and_focus_thunderbird()
    else:
        print("Aucun e-mail n'a été extrait. La règle de transfert ne sera pas appliquée.")
```

#### Explications :

- **`emails = get_emails(username, password, imap_url)`** : Récupère les e-mails.
- **`emails.sort(key=lambda email_msg: parsedate_tz(email_msg['Date']), reverse=True)`** : Trie les e-mails par date du plus récent au plus vieux.
- **`for email_msg in emails:`** : Boucle à travers les e-mails récupérés.
- **`print(f"{formatted_date} - {decoded_subject}")`** : Affiche la date et le sujet décodé de chaque e-mail.
- **`launch_and_focus_thunderbird()`** : Lance et met Thunderbird en avant-plan.

### Appel de la fonction principale

```python
process_emails()
```
```

### Comment utiliser :

1. **Copiez le contenu ci-dessus**.
2. **Ouvrez votre éditeur de texte favori** (comme Visual Studio Code, Notepad++, ou même un simple bloc-notes).
3. **Collez le contenu copié**.
4. **Enregistrez le fichier avec l'extension `.md`**, par exemple `documentation_script.md`.

Ensuite, vous pouvez visualiser le fichier markdown ou le convertir en PDF ou en d'autres formats selon vos besoins, comme expliqué précédemment.

Si vous avez des questions ou avez besoin de plus d'aide, n'hésitez pas à demander ! 😊
