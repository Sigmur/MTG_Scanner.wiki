# Magic The Gathering card scanner

## Revisions
* Rev 1 - Card distributor prototype
* Rev 2 - Card distributor above ground & filter test
* Rev 3 - Card distributor above ground & final filter system

## Hardware

| Name | Description & usage | Image |
| ------------- | ------------- | ------------- |
| Raspberry 3 B+ (1) | The brain of the operation, ~30€ | ![Alt text](https://github.com/Sigmur/MTG_Scanner/blob/master/imgs/parts/raspberry_pi_3.jpg?raw=true "Raspberry") |
| Arduino pro mini (~3/4+) | Used to drive the servos. A servo need a PWM signal, this type of arduino has 6 PWM pins, so 6 servos max per arduinos. They can be linked to handle 16/32/64 ... servos. | ![Alt text](https://github.com/Sigmur/MTG_Scanner/blob/master/imgs/parts/arduino.jpg?raw=true "Arduino pro mini") |
| Dupont wires (a LOT) | Buy a lot of them and watch them spread all around your workbench. | ![Alt text](https://github.com/Sigmur/MTG_Scanner/blob/master/imgs/parts/dupont_wires.jpg?raw=true "Dupont wires") |
| Stepper motor Nema 17 40Ncm (1) | Much torque, such precision (1.8°), very power (1.7A). Wow. Commonly found in cheap ass 3d printers (~10€/u). | ![Alt text](https://github.com/Sigmur/MTG_Scanner/blob/master/imgs/parts/NEMA17.jpg?raw=true "Stepper motor NEMA 17") |
| Stepper motor driver board L298N (1) | Required, or no vroom. ~5€/u | ![Alt text](https://github.com/Sigmur/MTG_Scanner/blob/master/imgs/parts/L298N.jpg?raw=true "L298N Stepper driver board") |
| Small servomotor SG90 (10+) | Used to move the filters, linked to the arduinos. ~2€/u | ![Alt text](https://github.com/Sigmur/MTG_Scanner/blob/master/imgs/parts/servo-sg90.jpg?raw=true "Servomotor SG90") |
| Photo sensor (1) | Used to detect if a card is right under the camera | ![Alt text](https://github.com/Sigmur/MTG_Scanner/blob/master/imgs/parts/photoresistor.jpg?raw=true "Raspberry") |
| USB Camera 'microscope' (1) | Not realy a microscope, ok magnification, manual calibration, with built in lighting. ~30€. | ![Alt text](https://github.com/Sigmur/MTG_Scanner/blob/master/imgs/parts/camera.jpg?raw=true "USB camera") |
| Lego (1 fuckton) | I don't have a CNC, but i've gathered the whole family Lego fortune. | - |
| Weird power supply (1) | I reconverted an old computer power supply, thank to our friendly german Great Scott for that trick. It's probably unsafe but heh. | - |

Overall cost ~150€

## Software

### Python 3.4
  
| Name  | Description |
| ------------- | ------------- |
| Pillow  | Image manipulation library, required for pytesseract.   |
| pytesseract  | Wrapper around Tesseract OCR, see https://pypi.org/project/pytesseract/#installation for more installation instructions |
| mtgsdk  | Will use later, wrapper for easy calls on MTG official API to get card datas  |
| opencv-contrib-python | OpenCV (cv2) is a huge and powerfull image manipulation library, but it's hard to setup on raspberry. I followed http://www.life2coding.com/install-opencv-3-4-0-python-3-raspberry-pi-3/ and had a few problems but got it working in the end  |

  Various required packages for tesseract, opencv, ect ect
  - sudo apt-get install libjpeg8-dev
  - sudo apt-get install libhdf5-dev
  - sudo apt-get install libhdf5-serial-dev
  - sudo apt install libqtgui4
  - sudo apt-get install tesseract-ocr
  
### Arduino

To speed up input/output :
https://github.com/mmarchetti/DirectIO
