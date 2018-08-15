Hardware Requirements
-	1x PC/Workstation for survey administration (Linux, Windows)
-	1x Internet- (via Internet) or WLAN-Router (for local network)
-	Tablet or desktop devices for survey (Android, Windows)

Getting started
-	Install CouchDB (version 1.6.1 or higher) on your backend server (Linux, Unix, Max OS X, Windows): http://couchdb.apache.org/ (See also the configuration instructions at the end of this document).
-	Copy/Paste and launch the backend app (AdminApp) on backend server
-	Connect backend server to Internet- or WLAN-router with fixed IP-adress
-	Copy/Paste and launch the survey app (SurveyApp) on tablets or desktops
-	Connect tablets or PC to IP-adress of the backend server

Importing survey data
-	Copy the testdata files (also available on GitHub for a 3 month period) on your backend server.

* Item 1
* Item 2
  * Item 2a
  * Item 2b
-	Launch AdminApp and go to tab “Import” and select the data from your file directory (“Datei auswählen”-button):
 *- “Warenkorb” (Basket of goods and services): Since the SurveyApp is multilingual (we cover three different language areas in Switzerland), you need to import the basket schemes in all three languages: files starting with “ErhSch_”. 
 *- “Preismeldestellen” (Outlets): imports all shops of the current survey period: file starting with “PMS_”
 *- “Preismeldungen” (Prices): imports all price data of the current survey period: files starting with “Prix_”
-	Press button “Importieren” (import), when all files selected.
-	The date of the last import is displayed to the right of the button when completed. Depending on the amount of data, the import can take several minutes.
-	Note: Data must correspond to the same month! Next month's import overwrites all existing data.
