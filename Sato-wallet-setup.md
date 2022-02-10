Welcome to the Sato wiki!

Follow this 3 easy steps and you are ready to go.
(If you have installed your wallet already, skip step 1.)

**Step 1**
Install your satowallet

Download the latest release of the Sato Wallet.

    unzip the satowallet
    install the wallet
    start the wallet (just so it creates the installation folders.)
    stop the wallet

# Windows Users
**Step 2**
Install the bootstrap

Download the latest bootstrap release, you will find it right under the satowallet file.

    unzip bootstrap.zip
    copy both folders “blocks” and “chainstate” (Ctrl + A, Ctrl + C)
    Open your windows filemanager (Windows Key + E)
    In the adressbar write:

    %AppData%\Sato\

    (Press Enter)
    Now paste the folders into the “sato” folder. (Ctril + V)

Now you have installed the bootstrap file with your wallet.

**Step 3**
 Add nodes

Open the folder where you installed your wallet. (If you cant find it search for sato-qt.exe)

    Right click and create a new text document.
    – Open the text document and paste the text under:

addnode=144.126.143.183:3333
addnode=207.244.250.197:3333
addnode=173.249.40.91:3333
addnode=216.158.229.196:3333
addnode=108.61.191.131:3333
addnode=[2001:19f0:5:4d92:5400:3ff:fe67:4696]:3333
addnode=95.93.62.32:3333
addnode=87.106.124.43:3333
addnode=188.79.252.6:3333

    Click “Archive”
    Click “Save as…”
    Click in the file-format scroll-down menu and change to “All”
    Save file as sato.conf

# **Linux users**
**Step 2.**
 Install the bootstrap

Download the latest bootstrap release, you will find it right under the satowallet file.

    unzip botstrap.zip -d bootstrap/; cd bootstrap
    cp -r * ~/.sato/

Now you have installed the bootstrap file with your wallet.

**Step 3.**
Add nodes

    nano ~/.sato/sato.conf

Cut & Paste

addnode=144.126.143.183:3333
addnode=207.244.250.197:3333
addnode=173.249.40.91:3333
addnode=216.158.229.196:3333
addnode=108.61.191.131:3333
addnode=[2001:19f0:5:4d92:5400:3ff:fe67:4696]:3333
addnode=95.93.62.32:3333
addnode=87.106.124.43:3333
addnode=188.79.252.6:3333

    Save (Ctrl+X, press y)

That´s it…
Now you can start you wallet and wait a few minutes until everything is loaded…
The time depends on how old the bootstrap is.

Best Regards
TEAM SATO