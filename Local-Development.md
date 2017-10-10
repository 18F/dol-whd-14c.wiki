
# Prerequisites
## WEB (front-end)
- Node JS (>6.11.4)
- NPM (>5.3.0)

## API (back-end)
- Visual Studio (>2015)
- [Download smtp dummy server](https://smtp4dev.codeplex.com/)
- DB2
  - download and install VS 2015 with update 3
  - download install DB2 express-c (Not Docker version)
  - download and install IBM Data studio
  - download and install "IBM Data Server Client Packages" [special_35279_ntx64_dsdriver_EN.exe](https://www-945.ibm.com/support/fixcentral/swg/downloadFixes?parent=ibm%7EInformation%2BManagement&product=ibm/Information+Management/IBM+Data+Server+Client+Packages&release=All&platform=All&function=fixId&fixids=special_35279_DSClients-ntx64-dsdriver-10.5.600.232-FP006%3A898521251824283008&includeRequisites=1&includeSupersedes=0&downloadMethod=http)
  - download and install "IBM Database Add-Ins for Visual Studio" [ibm_database_addins_for_visualstudio_v11.1.exe]
(https://www-01.ibm.com/marketing/iwm/iwm/web/reg/pick.do?source=swg-daivs&lang=en_US)
  - download and install "dotConnect for DB2" [dotConnect for DB2 2.2 Professional Trial](https://www.devart.com/dotconnect/db2/download.html)

# Setup
1. Clone this repository to your local machine
```
git clone
```
2. cd into dol-whd-14c

## Front-End
1. cd into DOL.WHD.Section14c-WEB
2. checkout desired branch in git
```
git checkout
```
3. run
```
npm install
```

3. run
```
npm start
```

4. visit https://localhost:3333 in your browser

## Backend

