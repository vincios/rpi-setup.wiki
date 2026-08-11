## Install
Just follow the official [docker](https://www.home-assistant.io/installation/linux#docker-compose) guide.

> [!TIP]
> Don't forget to change the config folder!

## Activate Advanced Mode
You can activate Advanced Mode under user profile page (click on the user's name at the bottom of the left sidebar).

## Edit configuration.yaml file
To edit the `configuration.yaml` file you have to [switch to homeassistant user](#switch-to-homeassistant-user).

You can also allow your default user (e.g. `pi`, or the equivalent one) to edit, adding it to the `homeassistant` group

```bash
$ sudo usermod -a -G homeassistant pi
```

⚠️ Change the `pi` user with your default one

Make also sure that the `.homeassistant` folder is writable by the group

```bash
$ sudo chmod -R g+w /home/homeassistant/.homeassistant
```

### With Visual Studio Code
Follow [this](https://indomus.it/progetti/modificare-i-file-di-configurazione-home-assistant-core-su-raspbian-con-visual-studio-code-vscode/) guide.

## Crowdsec integration
Enable Crowdsec protection against password bruteforce. 

In the Crowdsec folder, follow this steps

1. Edit the Crowdsec's `.env` file
   1.  Add the `crowdsecurity/home-assistant` collection to the `COLLECTIONS` variable
   2.  Add the path to the Home Assistant log file
    
        ```ini
        # .env
        HASS_LOG_FILE=/path/to/home-assistant.log
        ```

2. Mount the Home Assistant log folder into the Crowdsec container

    ```yaml
    # docker-compose.yml
    services:
      crowdsec:
        ...
        volumes:
          ...
          - ${HASS_LOG_FILE}:/var/log/home-assistant.log:ro  # Home Assistant integration
    ```

3. Create the `crowdsec/acquis.d/hass.yaml` file and ensure that it reflects this content

    ```yaml
    filenames:
      - /var/log/home-assistant.log
    labels:
      type: home-assistant
    ```

## Traefik configuration
1. Follow [Annex: Add custom dynamic configuration](#annex-add-custom-dynamic-configuration), use the following configuration:

    <details>
    <summary>✨ Click to see the code</summary>

    ```yml
    http:
    routers:
        homeassistant:
        rule: Host(`hass.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`)
        service: "homeassistant"

        # Enable the TLS encryption
        # Normally, you should not need to edit this section
        tls:
            certResolver: "duckdnsResolver"
            domains:
            - main: "{{ env "DUCKDNS_DOMAIN"}}.duckdns.org"
                sans:
                - "*.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org"

    # Service's urls where the request will be forwarded
    services:
        homeassistant:
        loadBalancer:
            servers:
              - url: "http://127.0.0.1:8123"
    ```

    </details>

2. Add the following lines to the `configuration.yaml` file

    ```yaml
    http:
      use_x_forwarded_for: true
      trusted_proxies:
        - 192.168.1.0/24
        - 127.0.0.1
        - ::1
        - fe80::/64
        - fe00::/64
        - fd00::/64
    ```

3. Add the external url to the Home Assistant network configuration (`Settings` > `System` > `Network`)

## Install HACS
Follow the [official](https://hacs.xyz/docs/installation/prerequisites) guide.

## Mosquitto installation and configuration
1. Install Mosquitto
    
	```bash
    $ sudo apt update
	$ sudo apt install mosquitto mosquitto-clients
	```

2. Stop service and edit configuration 

    ```bash
	$ sudo /etc/init.d/mosquitto stop
	```
	
3. Add these lines to the configuration file `/etc/mosquitto/mosquitto.conf`

    ```
    listener 1883
    allow_anonymous false
    password_file /etc/mosquitto/passwd
	```
	
	> 💡 The file should look like this:
    >
	> ```
    > # Place your local configuration in /etc/mosquitto/conf.d/
    > #
    > # A full description of the configuration file is at
    > # /usr/share/doc/mosquitto/examples/mosquitto.conf.example
    > 
    > pid_file /run/mosquitto/mosquitto.pid
    > 
    > persistence true
    > persistence_location /var/lib/mosquitto/
    > 
    > log_dest file /var/log/mosquitto/mosquitto.log
    > 
    > listener 1883
    > allow_anonymous false
    > password_file /etc/mosquitto/passwd
    > 
    > include_dir /etc/mosquitto/conf.d
	> ```
	
4. Create the password file and the user `mqtt_usr`. For this purpose, we'll use the `mosquitto_passwd` tool that execute both operations in a single line

    ``` bash
	$ sudo mosquitto_passwd -c /etc/mosquitto/passwd mqtt_usr
	```
	
	💡 You can also change the user username as you like. In this case remember to change the username also in the rest of this guide
	
5. The tool will prompt you to set a password. Type it

6. Start the MQTT service

    ```bash
	$ sudo systemctl enable mosquitto
    $ sudo systemctl start mosquitto
	```

- Now the MQTT borker il listening to the 1883 port. We can test it subscribing to a topic with the `mosquitto_sub` tool

    ``` bash
    $ mosquitto_sub -d -u [MQTT_USERNAME] -P [MQTT_PASSWORD] -t [TOPC]
    ```

    💡 Change `[MQTT_USERNAME]`, `[MQTT_PASSWORD]` and `[TOPC]` as well.

7. Add the [`MQTT`](https://www.home-assistant.io/integrations/mqtt/) integration to Home Assistant (via the user interface - the yaml configuration is not supported anymore).


To test the configuration we can subscribe to the `homeassistant/status` topic

```bash
$ mosquitto_sub -d -u mqtt_usr -P [MQTT_PASSWORD] -t homeassistant/status
```
   
Restart Home Assistant. You should receive a message like this:
	
```
Client mosqsub|20681-raspberry received PUBLISH (d0, q0, r0, m0, 'homeassistant/status', ... (6 bytes))
online
```

## Enable Alexa integration
Follow these two guides:
  - [Guide 1](https://www.home-assistant.io/integrations/alexa.smart_home/)
  - [Guide 2](https://www.saggiamente.com/2020/01/come-usare-home-assistant-con-alexa-gratuitamente-metodo-aggiornato-senza-nabucasa-e-token/)

## Enable Google Home integration
From these two guides: [guide 1](https://www.home-assistant.io/integrations/google_assistant/), [guide 2](https://indomus.it/guide/integrare-gratuitamente-google-home-assistant-con-home-assistant-via-gcp/).
1. Create Create a new project in the Actions on Google console

    - Open the [Actions on Google console](https://console.actions.google.com/)
	
    - Name the project `Home Assistant` and select language and country
  
    - Click on the `Smart Home` card, then click the `Start Building` button
  
    - Click `Name your Smart Home action` under `Quick Setup` to give your Action a name (Home Assistant will appear in the Google Home app as `[test] <Action Name>`
  
    - Click on the `Overview` tab at the top of the page to go back
  
    - Click `Build your Action`, then click `Add Action(s)`
  
    - Add your Home Assistant URL: 
    
        ```
        https://[YOUR HOME ASSISTANT URL:PORT]/api/google_assistant
        ```  
  
      in the Fulfillment URL box, replace the `[YOUR HOME ASSISTANT URL:PORT]` with the domain / IP address and the port under which your Home Assistant is reachable.
    
    - Click `Save`
  
    - Click the three little dots (more) icon in the upper right corner, select `Project settings`
  
    - Make note of the `Project ID` that are listed on the `GENERAL` tab of the Settings page

2. Setup `Account linking`

    - Start by going back to the `Overview` tab
    
    - Click on `Setup account linking` under the `Quick Setup` section
    
    - If asked, leave options as they default `No, I only want to allow account creation on my website` and select `Next`
      
    - Then if asked, for the `Linking type` select `OAuth` and `Authorization Code`. Click Next
    
    - Enter the following:
        - **Client ID**: 
  	    
  		    ```
  		    https://oauth-redirect.googleusercontent.com/r/[YOUR_PROJECT_ID]
  		    ````
  		   
		    (Replace [YOUR_PROJECT_ID] with your project ID from above)
  		
        - **Client Secret**: Anything you like, Home Assistant doesn’t need this field
  	  
        - **Authorization URL**: 
  	    
  		    ```
  	        https://[YOUR HOME ASSISTANT URL:PORT]/auth/authorize
  		    ```
  		
        - **Token URL**:
  	  
  	       ```
  	       https://[YOUR HOME ASSISTANT URL:PORT]/auth/token
           ```
  		
    - In the `Configure your client`, type `email` and click `Add scope`, then type `name` and click `Add scope` again
    
    - Do **NOT** check `Google to transmit clientID and secret via HTTP basic auth header`
    
    - Click `Next`, then click `Save`

3. Enter Action Informations

    - Start by going back to the `Overview` tab
    
    - Click on `Enter information required for the Actions directory` under the `Get ready for deployment` section
	
	- Compile `Description`, `Images` and `Contact details` paragraphs
	
	- In the `Privacy and consent` paragraph, enter `https://home-assistant.io` in both fields
	
	- Click `Save`
	
4. Configure the Service Account Key

    - In the Google Cloud Platform Console, go to the [Create Service account key](https://console.cloud.google.com/apis/credentials/serviceaccountkey) page
	
    - At the top left of the page next to “Google Cloud Platform” logo, select your project created in the Actions on Google console. Confirm this by reviewing the project ID and it ensure it matches
	
	- Click `Create Service Account`
	
	- Into `Service Account Name` insert `homeassistant`
	
	- Compile description field
	
	- Click `CREATE`
	
	- From the Role list, select `Service Accounts` > `Service Account Token Creator`
	
	- Click `CONTINUE` and then `DONE`
	
	- In the main page, click on the newly created account
	
    - Select `KEYS` tab
	
	- Click `ADD KEY` and `Create new key`
	
	- Select `JSON` and click `CREATE`
	
	- Save the downloaded file somewhere

5. Enable HomeGraph API

    - Go to the [Google HomeGraph API Console](https://console.cloud.google.com/apis/api/homegraph.googleapis.com/overview)
    
	- At the top left of the page next to “Google Cloud Platform” logo, select your project created in the Actions on Google console. Confirm this by reviewing the project ID and it ensure it matches
	
    - Click `ENABLE`

6. Configure Home Assistant
	
	- Copy the "Service Account Key" file downloaded in previous step into the `.homeassistant` folder
	
	- Create a `google.yaml` file
	
	- Add the `google_assistant` integration configuration in this file, following the [documentation](https://www.home-assistant.io/integrations/google_assistant/#configuration-variables). This is an example:
	
        ```yaml
        project_id: home-assistant-367e3
        service_account: !include home-assistant-367e3-5b1e0ab2d7a7.json
        report_state: true
        expose_by_default: false
        entity_config:
          switch.switch_cucina:
            name: "Luce Cucina"
            expose: true
            room: Cucina
          light.luce_camera:
            expose: false  # should be optional if expose_by_default is false
        ```
        
	    ⚠️ `project_id` and `service_account` are required fields. Write, respectively, the project id noted into step 1 and the "Service Account Key" file (downloaded in step 4) filename

    - Include the `google.yaml` file into the `configuration.yaml` file

        ```yaml
        google_assistant: !include google.yaml
        ```

7. Create the Auto Discovery automation (OPTIONAL)

    > 💡 If you manually expose your entities through the `google.yaml` file, you could also skip this part and manually start a device synchronization (through the `google_assistant.request_sync` service or the command “Ok Google, sync my devices”) each time you expose a new entity

    ⚠️ From 2023: add the automation via the user interface and configure it like below.

    To synchronize Home Assistant devices with the Google Home app without unlinking and relinking an account, you have to call the `google_assistant.request_sync` service (or say "Ok Google, sync my devices") each time you add a new device in Home Assistant that you wish to control via the Google Assistant integration.
	To avoid this, you can optionally setup an automation to call this service each time Home Assistant starts.
	
	- Take note of your Home Assistant user id. 
	
	  You can find it in Home Assistant under `Configuration` > `Users` > `[YOUR_USER_NAME]` > `ID`
    		
	- Copy it in a new field into the `.homeassistant`/`secrets.yaml` file (call it, for example, `google_agent_user_id`)
	
	- Add this at the end of the `.homeassistant`/`automations.yaml` file
	
	    ```yaml
		- alias: Google Assistant Sync
          trigger:
          - event: start
            platform: homeassistant
          condition: []
          action:
          - service: google_assistant.request_sync
            data:
              agent_user_id: !secret google_agent_user_id
	    ```

8. Test your action to generate the draft version Test App

    - Open the [Actions on Google console](https://console.actions.google.com/) and select the Home Assistant project
	
	- Select the `Develop` tab at the top of the page, then click `Account linking` on the left side
	
	- In the upper right hand corner select the `Test` button to generate the draft version Test App. 
	  If you don’t see this option, go to the `Test` tab instead, click on the `Settings` button in the top right below the header, and ensure `On device testing is enabled` (if it isn’t, enable it).
	  
	- You will be redirected to the `Test` tab. Write something into the field on top and press Enter. You will see an error on the right. Don't panic, it's normal.
	
	⚠️ You might have to repeat this operation after a period of time, likely around 30 days. You will notice it because device sync (service `google_assistant.request_sync` call) will fail with an 404 error.
	For more info, see [here](https://www.home-assistant.io/integrations/google_assistant/#404-errors-on-request-sync).

9. Restart Home Assistant

10. Add the action on Google Home App

    - On your phone, open the Google Home app
	
	- Click on the `+` button on the top left corner
	
	- Select `Configure device` and `Compatible with Google`
	
	- Into the services list you will find `[test] Home Assistant`
	
	- Login into your account
	
        💡 If you see an error like "Unsupported devices", probably there are errors in the `google.yaml` file (like a wrong entity id in the `entity_config` field)

	- Go back, you should see all your devices
	
	- Congratulations! Now configure them
	
11. **BONUS**: If you want to allow other household users to add this action to theirs accounts and control the devices, follow this [guide](https://www.home-assistant.io/integrations/google_assistant/#allow-other-users).


## Create a reload integration rest command
See [here](https://community.home-assistant.io/t/add-service-integration-reload/231940/52).

## Tips
### Scripts / Plugins / Custom Components / Blueprints

- [Blueprint] [Notify Mobile Companion App Devices](https://community.home-assistant.io/t/notify-mobile-companion-app-devices/512487)


### Other useful commands
- Verify Home Assistant service status

    ``` bash
    $ sudo systemctl status home-assistant@homeassistant
    ```

- Start Home Assistant service

    ``` bash
    $ sudo systemctl start home-assistant@homeassistant
    ````

- Stop Home Assistant service

    ``` bash
    $ sudo systemctl stop home-assistant@homeassistant
    ```

- Restart Home Assistant service

    ``` bash
    $ sudo systemctl restart home-assistant@homeassistant
    ```

- Disable Home Assistant service autostart

    ``` bash
    $ sudo systemctl disable home-assistant@homeassistant
    ```

- Read real time Home Assistant `systemlog` rows

    ``` bash
    $sudo tail -f /var/log/syslog | grep hass
    ```

- Read Home Assistant log output

    ``` bash
    $ sudo journalctl -f -u home-assistant@homeassistant
    ```

Because the log can scroll quite quickly, you can select to view only the error lines

    ``` bash
    $ sudo journalctl -f -u home-assistant@homeassistant | grep -i ‘error’
    ```

- Verify configuration by manual launch

    ``` bash
    $ hass --script check_config –h
    ```

