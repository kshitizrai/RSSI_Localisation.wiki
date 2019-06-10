# RSSI Localisation

What we are presenting here, is a processing code which gets RSSI values from multiple anchor nodes with fixed location and known coordinates between the Anchor Node and Target Nodes. Which is used to predict the x,y location of the target.

## Cloning the project at your local system

$ git clone https://github.com/kshitizrai/RSSI_Localisation_M3_Average.git

### Prerequisites

1. Processing IDE

## Running on your local system

1. After Installing Processing, connect the coordinator to your system, to receive the data. 
2. Clone the repository.
3. Check the baud rate of the coordinator and the port number(Generally on Linux->/dev/ttyUSB0)(Baud_Rate->38400)
4. Update the anchor.csv file with the MAC_Address of the anchor , x coordinate , y coordinate , n and one hop RSSI value of anchor.
5. Repeat the step 4 for all anchor you are planning to connect.
6. Update the tag.csv file with the MAC_Address of tag's you want to tag. 
7. Open the files in processing and change the COM_PORT variable in your machine.
8. Press the play button. 

###Examples:- 
Check anchor.csv and tag.csv to understand how the data need's to be entered in the files. 

### And coding style tests



## Authors

* **Kshitiz Rai** - 

See also the list of [contributors] who participated in this project.

