# OpenVAS-Installation-Tutorial-on-Kali-Linux
Here I will teach, in an objective and clear way, how to install the openVAS system!

OpenVAS is a system widely used by companies or ordinary users. This system is crucial in the search for vulnerabilities in a business environment, frequently used to look for weaknesses in systems, creating an opportunity to correct or strengthen them. 

🚀 Installation Steps

Step 1 -  Update the system repositories. The system needs to be as up-to-date as possible:
| sudo apt update && sudo apt full-upgrade -y |

Step 2 - Install the vulnerability manager:
| sudo apt install gvm -y |

Step 3 - Initial Setup -> This command downloads vulnerability signatures. 
Note: This process may take a while depending on your internet connection.
| sudo gvm-setup |

 ⚠️ **IMPORTANT - DO NOT SKIP**
 **Save your credentials!** At the end of the `sudo gvm-setup` process, the system will automatically generate an **admin password**. Make sure to copy and save it in a safe place immediately. You will need it to log in to the web interface.

 Steps 4 and 5 - Verify the installation and start the service.

| sudo gvm-check-setup && sudo gvm-start |

Step 5 - Browser
Finally, access it in your browser: https://127.0.0.1:9392

Congratulations! You have successfully completed the installation. 😊
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

References:
Kali Linux Tools Documentation:https://www.kali.org/tools/gvm/
Official Website:https://www.greenbone.net/en/
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
