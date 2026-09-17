## Overview
A fast, collaborative, knowledge base for your team built using React and Node.js. 

## Install
References: 
- [Outline Wiki](https://docs.getoutline.com/s/hosting/doc/docker-7pfeLP5a8t)


#### 1. Docker files
1. Start with this [template](https://github.com/vincios/rpi-setup/tree/main/General/Outline).

> [!TIP]
> Use this [script](basic-configuration#download-githubcom-repo-folder) to download the template.


2. Generate the database password
   1. Generate a random password, you can use any string
   2. Paste in a `secrets/pg_password.txt` file  
   3. Paste into the `.env` file, 
      at the `DB_PASSWORD` variable, under the `DATABASE` section

3. Generate the secret key
   1. Generate a random key
      
      ```bash
      openssl rand -hex 32
      ```

   2. Paste into the `secrets/outline_secret_key.txt` file

4. Generate the util secret key
   1. Generate a random key 
      
      ```bash
      openssl rand -hex 32
      ```

    2. Paste into the `secrets/outline_utils_secret.txt` file

> [!IMPORTANT]
> Make sure that all the secrets files doesn't end with a newline character. If you use `nano`, start it with the `-L` parameter.

5. Set the outline public url under the `URL` variable in the `.env` file

6. Chown the `Storage` folder to `1001:1001` or give to it `777` permissions.

#### 2. Configure Authentication
Outline doensn't offer an internal authentication system, but it relies on external SSO, OIDC, or SAML services.

See the Outline [documentation](https://docs.getoutline.com/s/hosting/doc/authentication-7ViKRmRY5o) for details
about supported options.

For example, to setup Google OAuth, follow the steps below.

> [!NOTE]
> The Outline [Google provider](https://docs.getoutline.com/s/hosting/doc/google-hOuvtCmTqQ) works only 
> with Google Workspaces accounts. To bypass this limitation, we'll configure Google OAuth 
> using the [generic OIDC](https://docs.getoutline.com/s/hosting/doc/oidc-8CPBm6uC0I) provider.

Firstly, we need to setup a Google Cloud Project: follow the Outline [howto](https://docs.getoutline.com/s/hosting/doc/google-hOuvtCmTqQ)
**until the `Credentials` section**. 

Same steps are reported below for reference.

1. Create a project
   1. Go to [https://console.cloud.google.com](https://console.cloud.google.com/)
   2. Create a project or use an existing one

2. Enable `API's & Services`
   1. Go to [APIs & Services](https://console.cloud.google.com/apis/dashboard)
   2. Click “Enable APIs and Services”
   3. Enable the [Google+ API](https://console.cloud.google.com/apis/library/plus.googleapis.com)

3. Enable the `OAuth consent screen`
   1. Go to [OAuth consent screen](https://console.cloud.google.com/apis/credentials/consent)
   2. Select `Internal` for the user type and click “Create” – If you are not a Google Workspace user you will not be able to select this option.It is advisable to use a different method of auth.
   3. Choose an “App name”
   4. Make sure that “Authorized domains” includes the domain you are using for Outline

4. Create `Credentials`
   1. Go to [Credentials](https://console.cloud.google.com/apis/credentials)
   2. Click on “Create credentials” and select “OAuth client ID”
   3. Choose `Web application` as the application type
   4. Under “Authorized JavaScript origins” enter your domain name again
   5. Under “Authorized redirect URIs” enter the URL (replacing the domain name): `http://docs.mycompany.com/auth/google.callback`
   6. Click “Save”
   7. Make a note of the `Client ID` and `Client Secret` values

5. Paste the `Client ID` and `Client Secret` values respectively into the `secrets/google_client_id.txt` 
   and `secrets/google_client_secret.txt` files.

> [!IMPORTANT]
> Make sure that all the secrets files doesn't end with a newline character. If you use `nano`, start it with the `-L` parameter.

#### 3. Configure email server
To support sending outgoing emails, (like sign-in emails), configure a SMTP server under the `EMAIL` section of the `.env` file. 

See the Outline [documentation](https://docs.getoutline.com/s/hosting/doc/smtp-cqCJyZGMIB) for details.

> [!IMPORTANT]
> Paste the SMTP password into the `secrets/smpt_password.txt` file.

For example, to use Gmail as SMTP server:

1. Generate a Gmail [app password](https://support.google.com/mail/answer/185833?hl=en) and paste it into the
    `secrets/smpt_password.txt` file (spaces included).

2. Configure the `EMAIL` section of the `.env` file as follow
    
    ```ini
    SMTP_SERVICE=Gmail
    SMTP_FROM_EMAIL=YOUR-GMAIL-ADDRESS
    SMTP_USERNAME=YOUR-GMAIL-ADDRESS  # @gmail.com included
    SMTP_PASSWORD_FILE=/run/secrets/smtp_password
    ```

#### 4. Run

1. First Run
    
    ```bash
    docker compose pull
    docker compose up -d
    ```

## Backup and restore
Use the `backup.sh` script contained in the [template](https://github.com/vincios/rpi-setup/tree/main/General/Outline). See the [backup and restore guide](backup-and-restore.md#outline).

> [!IMPORTANT]
> To run the script `jq` must be installed on the host.
