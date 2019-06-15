Welcome to the uvc wiki!
In order to create the masternode, you need only 3 steps to get over.

# Step1 Buy a VPS
You can use your budget to buy VPS from any carrier. MN does not require a lot of hardware, just 1CPU/1G of RAM is enough, and may cost as little as $5 per month.

# Step2 Download wallet 
Choose the version based on your operating system.We offer Win64 and Linux64 two versions.
After download you can read this guide to install the wallet: https://github.com/uvcproject/uvc/tree/master/doc
Once the UVC wallet is up and running, you can proceed to the next step.

# Step3 Gain your Masternode collateral
If you want to run the master node, you must prepare an unspent transaction output (UXTO) that is exactly equal to 10K UVC. In layman's terms, you have to buy 10,000 UVC from an exchange or market.Then transfer them to your wallet address and wait for at least 10 blocks to confirm.
Assuming that you have completed the above work, we can proceed to the next step.

# Step4 Config uvc.conf to enable masternode
the following items should be added to uvc.conf with associated value.  
masternode=1  
masternodeprivkey={your masternode's private key which is generated in step5}  
listen=1  
daemon=1  
externip= {your VPS's external ip}  

For example:  
masternode=1  
masternodeprivkey=mecfta5QSoSSNEWCqeBG4gvRPc72ZMX5rM1Fh7nfNqkBLKMjWv  
listen=1  
daemon=1  
externip= 5.9.25.40  

# Step5 Generate a Masternode private key
Open the console window of your wallet and execute the following instructions:  
masternode genkey  

You will get strings like this: mecfta5QSoSSNEWCqeBG4gvRPc72ZMX5rM1Fh7nfNqkBLKMjWv, which is the private key of your Masternode.fill this string in the corresponding location in the uvc.conf file mentioned above.