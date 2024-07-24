Day 1
Wireshark:
* First open a firefox browser in a linux or in windows
* search testfire.net and run the website
* At the top right there is a sign in option
![](http://testfire.net/)
* the above mentioned website there is a sign in page, click and go to that
* Now, open wireshark in the linux terminal
![wireshark](https://github.com/user-attachments/assets/1b56ab51-7a69-4aec-a893-b82980ccda19)
* In that image that is the home page for the wireshark, click on eth() on wireshark thats goes to that official terminal of the wireshark.
![Screenshot_2024-07-15_04_58_36](https://github.com/user-attachments/assets/f98ae00d-7817-4e13-86f2-507bb32bb5de)
* the shows that the scanning process in the wirehsrak.
* Now go the sign in page we before see, input the username, password and sign in to the website
![Screenshot_2024-07-15_05_01_03](https://github.com/user-attachments/assets/f1cafba6-c62f-4079-861e-370cd2574cc1)
* the image shows the result after we logged in search the command in search tab http.request.method=="POST"
![Screenshot_2024-07-15_05_03_07](https://github.com/user-attachments/assets/1c272b69-2c51-49af-9213-d8f282852f7e)
* in the above screenshot that shows the result of the search, in that there link that we login page click on that.
![Screenshot_2024-07-15_05_05_37](https://github.com/user-attachments/assets/9f2df443-0ed8-4923-ba78-a1db25b7ca24)
* in that screenshot that shows the username and password we entered in that web site. And this was completed.

Burpsuite:
* Open the Burpsuite in the kali linux, there is a proxy tab in that intercepter is to be off
![WhatsApp Image 2024-07-17 at 18 47 38](https://github.com/user-attachments/assets/a0ab222c-e472-4899-a79e-0a96a248175f)
* Open the browser terminal, type testfire.net. There is a signin tab enter the username and password, go to the burosuite and turn on the intercept, then login
![WhatsApp Image 2024-07-17 at 18 47 38 (1)](https://github.com/user-attachments/assets/ecfae089-9544-4cdc-84c3-9c4bca267798)
* The burpsuite were capture the login details, send that to the intruder by right click.
![WhatsApp Image 2024-07-17 at 18 47 39](https://github.com/user-attachments/assets/8455a729-634e-429c-8aaf-83c6af770965)
* Highlight the password and click the add button.
![WhatsApp Image 2024-07-17 at 18 47 40](https://github.com/user-attachments/assets/858b8718-08f7-4067-83e8-46d0b7e176cb)
* there is a payload tab and upload the xss payload by download from online resource.
![WhatsApp Image 2024-07-17 at 18 47 41](https://github.com/user-attachments/assets/8feb3f3b-bf07-4957-b895-124ecb6d683a)
* By the end click the 'start attack' and the scanning process will be held. if the length might be change then the password were be changed.
![WhatsApp Image 2024-07-17 at 18 47 42](https://github.com/user-attachments/assets/d18577cb-3d02-45d3-96e7-0758d911c94d)

Head command in Kali:
* Create a text file and save in a folder.
* Go to the command terminal and enter the command: head "Text file name.txt", it will show the first 10 row of entries in that text file.
![WhatsApp Image 2024-07-17 at 18 47 46](https://github.com/user-attachments/assets/a31e071a-5fa6-461c-ba05-3ddcb8d654bf)
* For so the all the entries use the command: cat "Text file name.txt"
![WhatsApp Image 2024-07-17 at 18 47 47](https://github.com/user-attachments/assets/577b0d2c-14e7-4aa0-a4a3-c0fafec2b345)
* If you want to show the details by the entry size you may use the command: head -"Length" "Text file name.txt".
![WhatsApp Image 2024-07-17 at 18 47 47 (1)](https://github.com/user-attachments/assets/70a19331-a884-4573-8e2b-c30af5f569f1)
* If you want to show the entries by number wise you may use the command: nl "Text file name.txt"
![WhatsApp Image 2024-07-17 at 18 47 48](https://github.com/user-attachments/assets/9dae7d08-99db-4819-a2ec-3846b6180224)

PS:
* It shows the process were currently running in the cureent shell.

![WhatsApp Image 2024-07-17 at 18 47 48 (1)](https://github.com/user-attachments/assets/10dfe651-8e1d-4a0e-90b3-6d627f359187)

PS aux:
* It shows the process were currently running in the whole system.
![WhatsApp Image 2024-07-17 at 18 47 49](https://github.com/user-attachments/assets/3eb3c993-ec07-4773-a18b-76ab8f701a41)

TBom:
Installation of the tbomb:
1) sudo apt install git clone github.com/TheSpeedx/TBomb.git

After that Tbomb were automatically installed type a command: bash TBomb.sh
then its go the root directory of tbomb
![1](https://github.com/user-attachments/assets/2a6257ef-4ec6-41a7-9a06-dbd473131cfc)
Then it ask certain details fill that
![2](https://github.com/user-attachments/assets/049e24e6-d537-4010-a220-f223620f1047)
Finally tbomb were run by the following details you provide
![3](https://github.com/user-attachments/assets/8439c173-a4b5-4e25-a17c-2e98800b69f6)

Steginography:
opEN a commend terminal in windows
save a jpg and txt in any folder of your pc
choose the directory where the jpg and txt fill where.
for steginography use the command: copy /b "img file name".jpg+"text file name".txt "output file name".txt
the output file were created and saved in the same file were the image and text is there.
![Screenshot 2024-07-19 100005](https://github.com/user-attachments/assets/19481a93-3c91-40c5-a1fb-f876424fed5f)
for the zip file do the same as the txt file way. instead of txt rewrite as zip file name and extention as zip.
![Screenshot 2024-07-19 100051](https://github.com/user-attachments/assets/cfe5a05a-1d75-44cc-8e03-f1e1c0d3565f)
