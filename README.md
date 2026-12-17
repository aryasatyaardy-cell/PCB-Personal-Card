# PCB-Personal-Card
This card will be kept in my wallet that have informations about my allergies and my blood type in case worst comes to happen, iykyk

This is what the PCB looks like

<img width="634" height="455" alt="image" src="https://github.com/user-attachments/assets/cb16269d-630b-47dc-ae2e-0139a991751b" />

This project is made following this HackClub guide with my own twist added!
https://advent.hackclub.com/app/mission/3/#overview

Note

Everhyting personal like the whales, my face, data, QR code, and added a functionality with 7.5cm ruller with the mm added (I kept forgetting that 1cm = 10mm) and compass that can create circles from 0.5cm radius up to 7.5cm radius

So this is a personal card that I want to keep inside my wallet so people know what's my blood type and my allergens if worst come to happen

## Image
First, I did not knowif this web us AI at first but I use it to convert my pic into a SVG file that can be uploaded to KiCAD

This is [the web](https://photo2vector.com/) that I use, it convert a normal pic into halftone, line art, or stencil, so you can add your pic to your card!

I use Canva pro for other elements that automatically convert elements to SVG file

## File arrangement
```
PCB-Personal-Card/
│
├── README.md
├── LICENSE
│
├── PCB/
│   ├── PCB-Personal-Card.kicad_pro
│   ├── PCB-Personal-Card.kicad_pcb
│   ├── PCB-Personal-Card.kicad_sch
│   │
│   └── Gerber/
│       └── Gerber_Files.zip
│
├── Images/
│   ├── PCB-Front.png
│   ├── PCB-Back.png
│   ├── PCB-3D-Render.png
│   └── PCB-Final.jpg
│
├── Resources/
│   ├── Photo2Vector/
│   └── Reference/
│
└── BOM/
    └── BOM.csv
```

## Feature
* Wallet size design (a standard 85mm x 55mm rectangle)
* Medical information
* QR code to fill your website in
* 7.5cm ruller with the mm labeled (such as 1cm = 10mm, 2cm = 20mm, and so on)
* 1mm diameter hole that act as a compass every 0.5cm so you can draw circle with 0.5cm radius up to 7.5cm
* NFC tag that you can flash a small data in it
* LED indicator to show that NFC energy transfer is completed
