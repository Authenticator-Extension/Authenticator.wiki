Encrypted backups cannot be restored from currently. Open an issue if you need to restore an encrypted backup.
***
1. Get your secrets. They should look something like this:
```json
{"22e991a1711a51f8aab522081666b5d3":{"account":"test","hash":"22e991a1711a51f8aab522081666b5d3","issuer":"","secret":"A3MUFPMUQTCNVAAODBRONWFL3KLOFPSK","type":"totp","encrypted":false,"index":0,"counter":0}}
```
2. Open a text editor (e.g. notepad)
3. Paste your secrets into your text editor. Ensure that nothing but your secrets are pasted into the editor.
4. Save the file as `secrets.json`
5. Open Authenticator and use the "Import / Export" menu to upload your secrets