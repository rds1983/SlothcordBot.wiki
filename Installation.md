### Prerequisites
* [Node.js v18.9.1+](https://nodejs.org/)
* Discord server with text channels named "bot-alerts", "bot-groups", "bot-emporium", "bot-epics" and "bot-forum"

### Installation
1. Create the new application at the [Discord Developer Portal](https://discord.com/developers/applications/).

2. Enable the message content intent at Bot tab:
![image](https://github.com/rds1983/SlothcordBot/assets/1057289/d88b15a5-c321-445f-91bb-5786421b59f1)

3. Generate the url at OAuth2 page with following permissions:
![image](https://github.com/rds1983/SlothcordBot/assets/1057289/796c3be7-83d6-4034-b619-5d19cd70dbf7)

4. Follow generated url and add the bot to the server.

5. Clone this repository.

6. Rename `config.json.template` to `config.json`. Edit it in a text editor and paste the bot's token. The latter could be grabbed from the "Bot" tab:
![image](https://github.com/rds1983/SlothcordBot/assets/1057289/fc58e517-b9e5-4ea2-a86a-4e3ec54e8ed4)

7. Rename `data.db.template` to `data.db`. That is sqlite database that stores various statistics(deaths/groups/sales/etc).

8. Rename `usersToCharacters.json.template` to `usersToCharacters.json`. That is map of discord users to their game characters. It is used in personal ratings(such as !mostdeadlyfor).

9. Install dependencies: `npm install`

10. Execute typescript: `npx tsc`

11. Start the server: `node Main.js`

