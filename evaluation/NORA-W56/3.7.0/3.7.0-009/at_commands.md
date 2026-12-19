# NORA-W56X AT Command Manual

Firmware version: v3.7.0

# Contents

[1 AT command settings](#at-command-settings)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1\.1 Definitions](#definitions)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1\.1\.1 Command description](#commanddescription)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1\.1\.2 Command line](#commandline)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1\.1\.3 Default values](#defaultvalues)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1\.1\.4 Information text responses and result codes](#infomation)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1\.1\.5 S\-parameters](#sparameters)<br>
[2 General operation](#general-operation)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.1 Start up](#startup)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.2 AT Command types](#atcommandtypes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.2\.1 Set command](#setcommand)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.2\.2 Read command](#readcommand)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.2\.3 Status command](#statuscommand)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.2\.4  Unsolicited result code \(URC\)](#unsolicited)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3 Data types](#datatypes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.1 String](#string)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.2 Integer](#integer)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.3 Enumerator](#enumerator)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.4  Byte\_Array](#bytearray)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.5 IPv4\_Addr](#ipv4addr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.6 IPv6\_Addr](#ipv6addr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.7 MAC\_Addr](#macaddr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.8 Bd\_Addr](#bdaddr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.9 Module\_Pin](#modulepin)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.10 List](#list)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2\.3\.11 Binary](#binary)<br>
[3 General](#general)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1 AT Commands](#u_31-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.1 AT \- Attention](#at)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.2 AT\+CGMI \- Manufacturer identification](#atcgmi)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.3 AT\+GMI \- Manufacturer identification](#atgmi)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.4 AT\+CGMM \- Model identification](#atcgmm)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.5 AT\+GMM \- Model identification](#atgmm)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.6 AT\+CGMR \- Software version identification](#atcgmr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.7 AT\+GMR \- Software version identification](#atgmr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.8 AT\+CGSN \- Serial number](#atcgsn)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.9 AT\+GSN \- Serial number](#atgsn)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.10 ATI \- Identification information](#ati)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.1\.11 AT\+CSGT \- Greeting Text](#atcsgt)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.2 Unsolicited Response Codes](#u_32-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3\.2\.1 \+STARTUP \- Startup indication](#startup)<br>
[4 System](#system)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1 AT Commands](#u_41-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.1 AT\+CPWROFF \- Module switch off](#atcpwroff)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.2 AT\+USYBLV \- Boot loader version](#atusyblv)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.3 AT\+USYFWUS \- Firmware Update using serial port](#atusyfwus)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.4 AT\+USYBL \- Start the boot loader command line interface](#atusybl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.5 AT\+USYFWUSP \- Firmware Update using SPI](#atusyfwusp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.6 AT\+USYBLSP \- Start the boot loader command line interface on SPI](#atusyblsp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.7 AT&W \- Store current configuration](#atw)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.8 AT\+USYLA \- Local Address](#atusyla)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.9 AT\+USYFR \- Factory Restore](#atusyfr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.10 AT\+USYDS \- Default Settings](#atusyds)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.11 AT\+USYUS \- Uart Settings](#atusyus)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.12 AT\+USYEC \- Error Code](#atusyec)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.13 AT\+USYEE \- Extended Error codes on/off](#atusyee)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.14 AT\+USYTU \- Set/Get system time in unix time format](#atusytu)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.15 AT\+USYHWP \- Host Wakeup Pin Configuration](#atusyhwp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.16 AT\+USYTI \- AT Transport Interface](#atusyti)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.17 ATE \- Echo On/Off](#ate)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.18 ATS \- S\-registers](#ats)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4\.1\.19 AT\+UTMES \- Transparent mode escape sequence settings](#atutmes)<br>
[5 Bluetooth](#bluetooth)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1 AT Commands](#u_51-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.1 AT\+UBTM \- Bluetooth Mode](#atubtm)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.2 AT\+UBTC \- Bluetooth Connect](#atubtc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.3 AT\+UBTP \- Bluetooth Persistent](#atubtp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.4 AT\+UBTPR \- Bluetooth Persistent Remove](#atubtpr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.5 AT\+UBTPL \- Bluetooth Persistent List](#atubtpl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.6 AT\+UBTDC \- Bluetooth Disconnect](#atubtdc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.7 AT\+UBTLN \- Bluetooth Local Name](#atubtln)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.8 AT\+UBTD \- Bluetooth Discovery](#atubtd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.9 AT\+UBTBGD \- Bluetooth Background Discovery](#atubtbgd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.10 AT\+UBTBGDS \- Bluetooth Background Discovery Stop](#atubtbgds)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.11 AT\+UBTDFD \- Bluetooth Discovery Data Filter](#atubtdfd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.12 AT\+UBTRSS \- Bluetooth RSSI](#atubtrss)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.13 AT\+UBTCL \- Bluetooth Connection List](#atubtcl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.14 AT\+UBTCST \- Bluetooth Connection Status](#atubtcst)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.15 AT\+UBTA \- Read which advertisements are currently running](#atubta)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.16 AT\+UBTADL \- Bluetooth Advertisement Data Legacy](#atubtadl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.17 AT\+UBTADLC \- Bluetooth Advertising Data Legacy Clear](#atubtadlc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.18 AT\+UBTADE \- Bluetooth Advertising Data Extended](#atubtade)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.19 AT\+UBTADEC \- Bluetooth Advertising Data Extended Clear](#atubtadec)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.20 AT\+UBTAES \- Bluetooth Advertisement Extended Settings \(obsolete\)](#atubtaes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.21 AT\+UBTAES0 \- Bluetooth Advertisement Extended Interval](#atubtaes0)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.22 AT\+UBTAES1 \- Bluetooth Advertisement Extended PHY](#atubtaes1)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.23 AT\+UBTAE \- Bluetooth Advertise Extended](#atubtae)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.24 AT\+UBTAED \- Bluetooth Advertise Extended Disable](#atubtaed)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.25 AT\+UBTASD \- Bluetooth Advertisement Scan Data](#atubtasd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.26 AT\+UBTASDC \- Bluetooth Scan Data Clear](#atubtasdc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.27 AT\+UBTAL \- Bluetooth Advertise Legacy Enable](#atubtal)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.28 AT\+UBTALD \- Bluetooth Advertise Legacy Disable](#atubtald)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.29 AT\+UBTAD \- Bluetooth Directed Advertisement](#atubtad)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.30 AT\+UBTADD \- Bluetooth Advertise Directed Disable](#atubtadd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.31 AT\+UBTCS \- Bluetooth Connection Settings](#atubtcs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.32 AT\+UBTALS \- Bluetooth Advertisement Legacy Settings](#atubtals)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.33 AT\+UBTSS \- Bluetooth Scan Settings](#atubtss)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.34 AT\+UBTIOC \- Bluetooth I/O Capabilities](#atubtioc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.35 AT\+UBTFPK \- Fixed BLE passkey](#atubtfpk)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.36 AT\+UBTBSM \- Bluetooth Bond Security Mode](#atubtbsm)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.37 AT\+UBTPM \- Bluetooth Pairing Mode](#atubtpm)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.38 AT\+UBTUC \- Bluetooth User Confirmation](#atubtuc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.39 AT\+UBTUPE \- User passkey entry](#atubtupe)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.40 AT\+UBTB \- Bluetooth Bond](#atubtb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.41 AT\+UBTUB \- Bluetooth Unbond](#atubtub)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.42 AT\+UBTBDL \- Bluetooth Bonded Devices List](#atubtbdl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.43 AT\+UBTDIS \- Bluetooth Device Information Service](#atubtdis)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.44 AT\+UBTPHYR \- Bluetooth PHY Request](#atubtphyr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.45 AT\+UBTMOP \- Bluetooth Max Output Power](#atubtmop)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.1\.46 AT\+UBTMOPC \- Bluetooth Max Output Power Clear](#atubtmopc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.2 Unsolicited Response Codes](#u_52-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.2\.1 \+UEBTC \- Event Bluetooth Connected](#uebtc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.2\.2 \+UEBTDC \- Event Bluetooth Disconnected](#uebtdc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.2\.3 \+UEBTB \- Event Bluetooth Bond status](#uebtb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.2\.4 \+UEBTUC \- Event Bluetooth User Confirmation](#uebtuc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.2\.5 \+UEBTUPD \- Event Bluetooth Passkey entry](#uebtupd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.2\.6 \+UEBTUPE \- Event Bluetooth Passkey request](#uebtupe)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.2\.7 \+UEBTPHYU \- Event Bluetooth PHY update](#uebtphyu)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[5\.2\.8 \+UEBTBGD \- Event Bluetooth Background Discovery](#uebtbgd)<br>
[6 GATT client](#gatt-client)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1 AT Commands](#u_61-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.1 AT\+UBTGPSD \- GATT Primary Services Discover](#atubtgpsd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.2 AT\+UBTGPSDU \- GATT Primary Services Discover by UUID](#atubtgpsdu)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.3 AT\+UBTGSCD \- GATT Service Characteristics Discover](#atubtgscd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.4 AT\+UBTGCDD \- GATT Characteristic Descriptors Discover](#atubtgcdd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.5 AT\+UBTGR \- GATT Read](#atubtgr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.6 AT\+UBTGRU \- GATT Read characteristic by UUID](#atubtgru)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.7 AT\+UBTGW \- GATT Write](#atubtgw)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.8 AT\+UBTGCCW \- GATT Client Configuration Write](#atubtgccw)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.9 AT\+UBTGWNR \- GATT Write with No Response](#atubtgwnr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.1\.10 AT\+UBTGWL \- GATT Write long](#atubtgwl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.2 Unsolicited Response Codes](#u_62-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.2\.1 \+UEBTGCN \- Event GATT Client Notification](#uebtgcn)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6\.2\.2 \+UEBTGCI \- Event GATT Client Indication](#uebtgci)<br>
[7 GATT Server](#gatt-server)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1 AT Commands](#u_71-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.1 AT\+UBTGS \- GATT Service define](#atubtgs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.2 AT\+UBTGC \- GATT Characteristic define](#atubtgc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.3 AT\+UBTGHCC \- GATT Host Controlled Characteristic](#atubtghcc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.4 AT\+UBTGD \- GATT Descriptor define](#atubtgd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.5 AT\+UBTGSA \- GATT Service Activate](#atubtgsa)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.6 AT\+UBTGRRR \- GATT Read Request Respond](#atubtgrrr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.7 AT\+UBTGNS \- GATT Notification Send](#atubtgns)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.8 AT\+UBTGIS \- GATT Indication Send](#atubtgis)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.9 AT\+UBTGAV \- GATT Attribute Value](#atubtgav)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.10 AT\+UBTGRRRE \- GATT Read Request Respond with error code](#atubtgrrre)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.11 AT\+UBTGWRE \- GATT Write Respond with Error code](#atubtgwre)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.12 AT\+UBTGWRR \- GATT Write Request Respond](#atubtgwrr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.1\.13 AT\+UBTGSCI \- GATT Service Changed Indication](#atubtgsci)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.2 Unsolicited Response Codes](#u_72-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.2\.1 \+UEBTGCW \- Event GATT Server Write](#uebtgcw)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.2\.2 \+UEBTGRR \- Event GATT Server Read Response](#uebtgrr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[7\.2\.3 \+UEBTGIC \- Event GATT Server Indication Confirmation](#uebtgic)<br>
[8 Wi\-Fi](#wi-fi)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1 AT Commands](#u_81-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.1 AT\+UWHN \- Wi\-Fi Host Name](#atuwhn)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.2 AT\+UWSSE \- Wi\-Fi Station Enterprise security](#atuwsse)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.3 AT\+UWSS \- Wi\-Fi Security Config](#atuwss)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.4 AT\+UWSSP \- Wi\-Fi Station PEAP security](#atuwssp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.5 AT\+UWSSET \- Wi\-Fi Station Security Enterprise Tunneled](#atuwsset)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.6 AT\+UWSSW \- Wi\-Fi Station Security WPA](#atuwssw)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.7 AT\+UWSSO \- Wi\-Fi Station Security Open](#atuwsso)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.8 AT\+UWSCP \- Wi\-Fi Station Connection Parameters](#atuwscp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.9 AT\+UWSIPS \- Wi\-Fi Station IP Static configuration](#atuwsips)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.10 AT\+UWSIPD \- Wi\-Fi Station IP with DHCP](#atuwsipd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.11 AT\+UWSIP \- Wi\-Fi Station IP configuration](#atuwsip)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.12 AT\+UWAPIPS \- Wi\-Fi Access Point IP Static configuration](#atuwapips)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.13 AT\+UWAPIP \- Wi\-Fi Access Point IP configuration](#atuwapip)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.14 AT\+UWSC \- Wi\-Fi Station Connect](#atuwsc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.15 AT\+UWSDC \- Wi\-Fi Station Disconnect](#atuwsdc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.16 AT\+UWSNST \- Wi\-Fi Station Network Status](#atuwsnst)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.17 AT\+UWRD \- Wi\-Fi Regulatory Domain](#atuwrd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.18 AT\+UWCL \- Wi\-Fi Channel List](#atuwcl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.19 AT\+UWCLR \- Wi\-Fi Channel List Reset](#atuwclr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.20 AT\+UWAC \- Wi\-Fi Active Channels](#atuwac)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.21 AT\+UWMOP \- Set Max Wi\-Fi Output Power](#atuwmop)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.22 AT\+UWMOPC \- Wi\-Fi Max Output Power Clear](#atuwmopc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.23 AT\+UWSSC \- Wi\-Fi Station Scan](#atuwssc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.24 AT\+UWSST \- Wi\-Fi Station Status](#atuwsst)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.25 AT\+UWAPA \- Wi\-Fi Access Point Activate](#atuwapa)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.26 AT\+UWAPD \- Wi\-Fi Access Point Deactivate](#atuwapd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.27 AT\+UWAPCP \- Wi\-Fi AP Connection Parameters](#atuwapcp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.28 AT\+UWAPSW \- Wi\-Fi AP Security WPA](#atuwapsw)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.29 AT\+UWAPSO \- Wi\-Fi AP Security Open](#atuwapso)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.30 AT\+UWAPS \- Wi\-Fi AP Security](#atuwaps)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.31 AT\+UWAPCS \- Wi\-Fi Access Point Connected Stations](#atuwapcs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.32 AT\+UWAPNST \- Wi\-Fi Access Point Network Status](#atuwapnst)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.33 AT\+UWSROE \- Wi\-Fi Station Roaming Enable/Disable](#atuwsroe)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.1\.34 AT\+UWSROS \- Wi\-Fi Station Roaming Settings](#atuwsros)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2 Unsolicited Response Codes](#u_82-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.1 \+UEWLU \- Event Wi\-Fi Link Up](#uewlu)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.2 \+UEWLD \- Event Wi\-Fi Link Down](#uewld)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.3 \+UEWSNU \- Event Wi\-Fi Station Network Up](#uewsnu)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.4 \+UEWSND \- Event Wi\-Fi Station Network Down](#uewsnd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.5 \+UEWSRSI \- Event Wi\-Fi Station Roaming Switch Initiated](#uewsrsi)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.6 \+UEWSRSF \- Event Wi\-Fi Station Roaming Switch Failed](#uewsrsf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.7 \+UEWSRSC \- Event Wi\-Fi Station Roaming Switch Completed](#uewsrsc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.8 \+UEWAPNU \- Event Wi\-Fi Access Point Network Up](#uewapnu)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.9 \+UEWAPND \- Event Wi\-Fi Access Point Network Down](#uewapnd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.10 \+UEWAPU \- Event Wi\-Fi Access Point Up](#uewapu)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.11 \+UEWAPD \- Event Wi\-Fi Access Point Down](#uewapd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.12 \+UEWAPSA \- Event Wi\-Fi Access Point Station Associated](#uewapsa)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[8\.2\.13 \+UEWAPSDA \- Event Wi\-Fi Access Point Station Disassociated](#uewapsda)<br>
[9 Socket](#socket)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1 AT Commands](#u_91-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.1 AT\+USOCR \- Create Socket](#atusocr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.2 AT\+USOPCR \- Create Persistent Socket](#atusopcr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.3 AT\+USOTLS \- Socket TLS](#atusotls)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.4 AT\+USOC \- Socket Connect](#atusoc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.5 AT\+USOP \- Socket Persistent](#atusop)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.6 AT\+USOPR \- Socket Persistent Remove](#atusopr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.7 AT\+USOPL \- Socket Persistent List](#atusopl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.8 AT\+USORM \- Socket Receive Mode](#atusorm)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.9 AT\+USOWS \- Socket Write String](#atusows)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.10 AT\+USOWB \- Socket Write Binary](#atusowb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.11 AT\+USOCL \- Close socket](#atusocl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.12 AT\+USORS \- Socket Read String](#atusors)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.13 AT\+USORB \- Socket Read Binary](#atusorb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.14 AT\+USOE \- Socket Error](#atusoe)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.15 AT\+USOB \- Socket Bind](#atusob)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.16 AT\+USOL \- Socket Listen](#atusol)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.17 AT\+USORF \- Socket Read From \(obsolete\)](#atusorf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.18 AT\+USORFS \- Socket ReceiveFrom String](#atusorfs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.19 AT\+USORFB \- Socket ReceiveFrom Binary](#atusorfb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.20 AT\+USOSTS \- Socket SendTo String](#atusosts)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.21 AT\+USOSTB \- Socket SendTo Binary](#atusostb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.22 AT\+USOPA \- Socket Peer Address](#atusopa)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.23 AT\+USOST \- Socket Status](#atusost)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.24 AT\+USOO \- Socket Options](#atusoo)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.25 AT\+USOH \- Socket Host by Name](#atusoh)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.1\.26 AT\+USOMG \- Socket Multicast Group](#atusomg)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.2 Unsolicited Response Codes](#u_92-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.2\.1 \+UESOC \- Event Socket Connection](#uesoc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.2\.2 \+UESODA \- Event Socket Data Available](#uesoda)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.2\.3 \+UESODS \- Event Socket Data String](#uesods)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.2\.4 \+UESODSF \- Event Socket Data String From](#uesodsf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.2\.5 \+UESODB \- Event Socket Data Binary](#uesodb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.2\.6 \+UESODBF \- Event Socket Data Binary From](#uesodbf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.2\.7 \+UESOCL \- Event Socket Closed](#uesocl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9\.2\.8 \+UESOIC \- Event Socket Incoming Connection](#uesoic)<br>
[10 MQTT](#mqtt)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1 AT Commands](#u_101-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.1 AT\+UMQCP \- MQTT Connection Parameters](#atumqcp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.2 AT\+UMQC \- MQTT Connect to Broker](#atumqc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.3 AT\+UMQKA \- MQTT Keep Alive](#atumqka)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.4 AT\+UMQLWT \- MQTT Last Will and Testament](#atumqlwt)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.5 AT\+UMQTLS \- MQTT TLS Configuration](#atumqtls)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.6 AT\+UMQDC \- MQTT Disconnect](#atumqdc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.7 AT\+UMQPS \- MQTT Publish String](#atumqps)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.8 AT\+UMQPB \- MQTT Publish Binary](#atumqpb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.9 AT\+UMQS \- MQTT Subscribe](#atumqs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.10 AT\+UMQRS \- MQTT Read String](#atumqrs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.1\.11 AT\+UMQRB \- MQTT Read Binary](#atumqrb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.2 Unsolicited Response Codes](#u_102-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.2\.1 \+UEMQC \- Event MQTT Connected](#uemqc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.2\.2 \+UEMQDC \- Event MQTT Disconnected](#uemqdc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.2\.3 \+UEMQDA \- Event MQTT Data Available](#uemqda)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.2\.4 \+UEMQDD \- Event MQTT Data Dropped](#uemqdd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.2\.5 \+UEMQPC \- Event MQTT Publish Completed](#uemqpc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[10\.2\.6 \+UEMQSC \- Event MQTT Subscribe Completed](#uemqsc)<br>
[11 Security](#security)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[11\.1 AT Commands](#u_111-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[11\.1\.1 AT\+USECR \- Security Certificate Remove](#atusecr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[11\.1\.2 AT\+USECUB \- Security Certificate Upload Binary](#atusecub)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[11\.1\.3 AT\+USECL \- Security Certificates List](#atusecl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[11\.1\.4 AT\+USECD \- Security Certificates Details](#atusecd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[11\.1\.5 AT\+USETE \- Security TLS Extensions](#atusete)<br>
[12 SPS](#sps)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.1 AT Commands](#u_121-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.1\.1 AT\+USPSC \- SPS Connect](#atuspsc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.1\.2 AT\+USPS \- SPS \- Enable/Disable Service](#atusps)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.1\.3 AT\+USPSWS \- SPS Write String](#atuspsws)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.1\.4 AT\+USPSWB \- SPS Write Binary](#atuspswb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.1\.5 AT\+USPSRM \- SPS Receive Mode](#atuspsrm)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.1\.6 AT\+USPSRS \- SPS Read String](#atuspsrs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.1\.7 AT\+USPSRB \- SPS Read Binary](#atuspsrb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.2 Unsolicited Response Codes](#u_122-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.2\.1 \+UESPSC \- Event SPS Connection](#uespsc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.2\.2 \+UESPSDC \- Event SPS Disconnection](#uespsdc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.2\.3 \+UESPSDS \- Event SPS Data String](#uespsds)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.2\.4 \+UESPSDB \- Event SPS Data Binary](#uespsdb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[12\.2\.5 \+UESPSDA \- Event SPS Data Available](#uespsda)<br>
[13 Transparent](#transparent)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[13\.1 AT Commands](#u_131-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[13\.1\.1 AT\+UTM \- Transparent Mode](#atutm)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[13\.1\.2 AT\+UTMP \- Transparent Mode Persistent](#atutmp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[13\.1\.3 AT\+UTMPC \- Transparent Mode Persistent Clear](#atutmpc)<br>
[14 Diagnostics](#diagnostics)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[14\.1 AT Commands](#u_141-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[14\.1\.1 AT\+UDGP \- Diagnostics Ping](#atudgp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[14\.1\.2 AT\+UDGSP \- Diagnostics Stop Ping](#atudgsp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[14\.1\.3 AT\+UDGI \- Diagnostics Iperf](#atudgi)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[14\.2 Unsolicited Response Codes](#u_142-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[14\.2\.1 \+UEDGPC \- Event Ping Complete](#uedgpc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[14\.2\.2 \+UEDGP \- Event Ping Response](#uedgp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[14\.2\.3 \+UEDGIC \- Event Iperf Complete](#uedgic)<br>
[15 Network Time](#network-time)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[15\.1 AT Commands](#u_151-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[15\.1\.1 AT\+UNTE \- Set/Get NTP client status](#atunte)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[15\.1\.2 AT\+UNTSC \- Set/Get NTP servers](#atuntsc)<br>
[16 HTTP](#http)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1 AT Commands](#u_161-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.1 AT\+UHTCFRE \- HTTP Client Follow Redirect Enable/Disable](#atuhtcfre)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.2 AT\+UHTCCP \- HTTP Client Connection Parameters](#atuhtccp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.3 AT\+UHTCTLS \- HTTP Client TLS Configuration](#atuhtctls)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.4 AT\+UHTCDC \- HTTP Client Disconnect](#atuhtcdc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.5 AT\+UHTCGH \- HTTP Client Get Header](#atuhtcgh)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.6 AT\+UHTCGBB \- HTTP Client Get Body Binary](#atuhtcgbb)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.7 AT\+UHTCGBS \- HTTP Client Get Body String](#atuhtcgbs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.8 AT\+UHTCRHAF \- HTTP Client Request Header Add Field](#atuhtcrhaf)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.9 AT\+UHTCRHCS \- HTTP Client Request Header Custom String](#atuhtcrhcs)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.10 AT\+UHTCRHC \- HTTP Client Request Header Clear](#atuhtcrhc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.11 AT\+UHTCRP \- HTTP Client Request Path](#atuhtcrp)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.12 AT\+UHTCRG \- HTTP Client Request GET](#atuhtcrg)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.13 AT\+UHTCRGH \- HTTP Client Request GET Header](#atuhtcrgh)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.14 AT\+UHTCRD \- HTTP Client Request DELETE](#atuhtcrd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.15 AT\+UHTCRDH \- HTTP Client Request DELETE Header](#atuhtcrdh)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.16 AT\+UHTCRPOS \- HTTP Client Request POST String](#atuhtcrpos)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.17 AT\+UHTCRPOB \- HTTP Client Request POST Binary](#atuhtcrpob)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.18 AT\+UHTCRPOH \- HTTP Client Request POST Header](#atuhtcrpoh)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.19 AT\+UHTCRPUS \- HTTP Client Request PUT String](#atuhtcrpus)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.20 AT\+UHTCRPUB \- HTTP Client Request PUT Binary](#atuhtcrpub)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.1\.21 AT\+UHTCRPUH \- HTTP Client Request PUT Header](#atuhtcrpuh)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.2 Unsolicited Response Codes](#u_162-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.2\.1 \+UEHTCDC \- Event HTTP Client Disconnected](#uehtcdc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[16\.2\.2 \+UEHTCRS \- Event HTTP Client Request Status](#uehtcrs)<br>
[17 mDNS](#mdns)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1 AT Commands](#u_171-at-commands)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1\.1 AT\+UMDE \- mDNS Enable](#atumde)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1\.2 AT\+UMDHN \- mDNS Host Name](#atumdhn)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1\.3 AT\+UMDSA \- mDNS Service Add](#atumdsa)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1\.4 AT\+UMDSR \- mDNS Service Remove](#atumdsr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1\.5 AT\+UMDSL \- mDNS Service List](#atumdsl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1\.6 AT\+UMDTRA \- mDNS TXT Record Add](#atumdtra)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1\.7 AT\+UMDTRR \- mDNS TXT Record Remove](#atumdtrr)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1\.8 AT\+UMDTRL \- mDNS TXT Record List](#atumdtrl)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.1\.9 AT\+UMDTRC \- mDNS TXT Record Clear](#atumdtrc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.2 Unsolicited Response Codes](#u_172-unsolicited-response-codes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.2\.1 \+UEMDU \- Event mDNS Up](#uemdu)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.2\.2 \+UEMDD \- Event mDNS Down](#uemdd)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[17\.2\.3 \+UEMDCD \- Event mDNS Conflict Detected](#uemdcd)<br>

<a name="at-command-settings" id="at-command-settings"></a>
# **1 AT command settings**
u-blox short range modules provide at least one physical serial interface for configuration and data transport.
At module power on, the module enters the command mode. For more details on the command mode, see

For module and terminal connection and settings, see the corresponding evaluation kit user guide.

<a name="definitions" id="definitions"></a>
## **1.1 Definitions**
In this document, the following naming conventions are used:
- DCE (Data Communications Equipment): u-blox short range module
- DTE (Data Terminal Equipment) or TE (Terminal Equipment): The terminal that issues the command to the
module.

The terms DCE and DTE are used in the serial interface context. The DCE interface can operate in the following
modes:
- AT mode: The DCE waits for AT command instructions. The DCE interprets all the characters
received as commands to execute. The DCE may send responses back to the DTE indicating the outcome
of the command or further information without having received any command from the DTE (for example,
 unsolicited response code - URC).
- Transparent mode (TM): The DCE transfers data after having sent the AT+UTM or AT+UTMP command; all characters sent to the DCE
are intended to be transmitted to the remote party. Any further characters received over the serial link are
deemed to be from the remote party, and any characters sent are transmitted to the remote party.
- Transparent mode persistent (TMP): The same as Transparent mode (TM) but it is possible to store the setting and enter this mode at start up.


It is possible to switch from the Transparent mode (TM) and Transparent mode persistent (TMP)to command mode in the following ways:
• Using the escape sequence: For more details, see Escape Character S2

<a name="commanddescription" id="commanddescription"></a>
### **1.1.1 Command description**
The AT commands configure and enable the short range module functionality according to 3GPP normative
and u-blox specifications. The AT commands are issued to the module via a hyper terminal through a command
line and are described in the following sections. A general description of each command is provided including
functionalities, correct syntax to be provided by the TE/DTE and allowed responses.
The command description defines each named parameter with its type, range (valid / acceptable values),
 default value (when available) and factory default setting (when applicable).
In this document, <CR><LF> are intentionally omitted in the command syntax. See Chapter 1.1.2 and
Chapter 1.1.4 for more information.

<a name="commandline" id="commandline"></a>
### **1.1.2 Command line**
The AT commands are typically issued to the short range modules using a command line with the following
generic syntax:
"AT"<command_name><string><S3_character>
Where:
- "AT": The prefix to be set at the beginning of each command line
- <command_name>: The command name string; it can have a "+" character as prefix
- <string>: The string consisting of the value parameters following the syntax provided in this manual.

The following rules are used when describing the command syntax:
- <...>: The name in angle brackets is a parameter. The brackets themselves do not appear in the
command line
- [...]: The square brackets represent the optional parameters of a command or an optional part of the DCE
information text response. Brackets themselves do not appear in the command line. When a parameter
is not given, the value will be set to the default value provided in the command description
- <S3_character>: The command line termination character; it can be set with Command line termination
character S3 command; the factory-programmed termination character is \<CR\>.
The command line is not case sensitive.
The serial interface driver generally does not allow a new command until the previous one has been terminated
by "OK" or an error message.

<a name="defaultvalues" id="defaultvalues"></a>
### **1.1.3 Default values**
If the command has optional parameters, and default values are not specified, the default values are assumed
as follows:
- For parameters of type Number, the default value is 0
- For parameters of type String, the default value is an empty string

<a name="infomation" id="infomation"></a>
### **1.1.4 Information text responses and result codes**
The response format is as follows:
- Information text response(s): <S3_character><S4_character><text><S3_character><S4_character>
- Result codes: <S3_character><S4_character><verbose code><S3_character><S4_character>
where
- <S3_character> is the command line termination character; it can be set with S3 command
- <S4_character> is the linefeed character; it can be set with S4 command
If the command line is successfully processed and the command is correctly executed, in verbose response
format the string "OK" is sent as a final result code.
Intermediate output and descriptive output of a command are formatted as information text responses;
If more than one string has to be printed out (see for example Bluetooth Discovery {ref:AT+UBTD} command description),
additional command line termination and linefeed characters can be inserted for the sake of readability.
If the command is not accepted by the DCE, an error result code will be displayed. The error result has the
following format:
• <S3_character><S4_character>ERROR<S3_character><S4_character>
When using commands in <data_format> Binary, for example +AT+USPSWB, the formating of the AT command differs a bit from regular AT commands.

<a name="sparameters" id="sparameters"></a>
### **1.1.5 S-parameters**
The S-parameters, as specified in ITU-T recommendation V250, constitute a group of commands that begin
with the string "ATS". They are generally indicated as S registers and are used to configure the way the module
operates. Their syntax is:
ATS<parameter_number>?
ATS<parameter_number>=<value>
The number following the "ATS" is the referenced S parameter.
u-blox short range modules support the following set of S-parameters (<parameter_number>):
- 2: escape character setting (for more details see the S2)
- 3: command line termination character setting (for more details see the S3)
- 4: response formatting character setting (for more details see the S4)
- 5: command line editing character setting (for more details see the S5)

<a name="general-operation" id="general-operation"></a>
# **2 General operation**

<a name="startup" id="startup"></a>
## **2.1 Start up**
Start up mode is AT mode by default, if Persistent Transparent mode is use see AT+UTMP command.

<a name="atcommandtypes" id="atcommandtypes"></a>
## **2.2 AT Command types**

<a name="setcommand" id="setcommand"></a>
### **2.2.1 Set command**
A set command configures preferred settings for the specified command. The set command is the only way to
set the preferred settings in the DCE. Parameters set with a set command will be used immediately and the
parameters can be stored to the start up database using &W.
Some Set commands requires a reboot before using. Store with &W and reset with +CPWROFF.

<a name="readcommand" id="readcommand"></a>
### **2.2.2 Read command**
A read command provides current setting of the command parameters. It is used to find out the current
command configuration.

<a name="statuscommand" id="statuscommand"></a>
### **2.2.3 Status command**
A status command provides current operating status of the module.

<a name="unsolicited" id="unsolicited"></a>
### **2.2.4  Unsolicited result code (URC)**
An unsolicited result code is a string message (provided by the DCE) that is not triggered as a information
text response to a previous AT command and can be output, when enabled, at any time to inform the DTE of
a specific event or status change. The URC can have the same name of the command that enables it or can
be enabled by another command.

<a name="datatypes" id="datatypes"></a>
## **2.3 Data types**
The definition of each command specifies the data types used for values associated with the command. The
different data types are listed below and are described in the following subsections:
- String
- Integer
- Enumerator
- Byte_Array
- IPv4_Addr
- IPv6_Addr
- MAC_Addr
- Bd_Addr
- Module_Pin
- List
- Binary

<a name="string" id="string"></a>
### **2.3.1 String**
A string shall consist of a sequence of displayable characters from the ISO 8859-1 character set, except for characters `\`, `"` and some special characters, see table below. A string constant shall be delimited by two double quote `"` characters, for example, "Donald Duck". If the double quote character `"` is to be used within a string, for example, "My friend "Bono" is a singer", they have to be represented as the escape character `\"`. If the backslash character `\` is to be used within a string constant, it has to be represented as the escape character `\\`. An empty string is represented by two adjacent delimiters - `""`.

| Escape character | Special character|
| ----------|----------|
| `\r` | Carriage return
| `\n` | New line
| `\t` | Tab
| `\b` | Backspace
| `\"` | For using `"` character inside an AT string
| `\\` | Backslash
| `\0` | Null character
| `\xHH` | For representing any byte. HH is 2 hex characters

<a name="integer" id="integer"></a>
### **2.3.2 Integer**
An integer value consists of a sequence of characters, all in the range {0..9} plus a possible minus ("-") sign for
negative values. Numeric constants are expressed in decimal format only.

<a name="enumerator" id="enumerator"></a>
### **2.3.3 Enumerator**
An enumerator value is actually an integer, where all its possible values are specified in each case. Only the
defined values are accepted for the command in question.

<a name="bytearray" id="bytearray"></a>
### **2.3.4  Byte_Array**
A Byte_Array consists of a sequence of characters expressed in two digit hexadecimal in the ranges {0..9}, {a..f}
and {A..F}. The hexadecimal values are grouped together without delimiters; an example of Byte_Array (three
values) is "800000" (Bit 23 is set), excluding the double quote characters.

<a name="ipv4addr" id="ipv4addr"></a>
### **2.3.5 IPv4_Addr**
An IPv4_Addr is a special text string in dotted decimal notation form (that is, four numbers in the range 0-255
separated by periods). An IPv4_Addr is not delimited by double quotes; an example IP address is
"192.168.0.1", excluding the double quote characters.

<a name="ipv6addr" id="ipv6addr"></a>
### **2.3.6 IPv6_Addr**
An IPv6_Addr is a special text string represented as eight groups of four hexadecimal digits, each group
representing 16 bits (two octets) and surrounded by brackets. The groups are separated by colons (\:). An
IPv6_Addr is not delimited by double quotes; an example of an IPv6 address is
"[2001:0db8:85a3:0000:0000:8a2e:0370:7334]", excluding the double quote characters.

Host names and addresses given as a String parameter, for example `<host_address>` of `AT+USOC`, are
delimited by double quotes like any other String.

<a name="macaddr" id="macaddr"></a>
### **2.3.7 MAC_Addr**
A MAC_Addr is a Byte_Array of fixed length (6 values, that is 12 hexadecimal characters). An example MAC_Addr
is "01A0F7101C08", excluding the double quote characters.

<a name="bdaddr" id="bdaddr"></a>
### **2.3.8 Bd_Addr**
A Bd_Addr is a MAC_Addr followed an optional address type, "r" for random address and "p" for public address.
If the address type is omitted, it will default to public. An example Bd_Addr is "01A0F7101C08p", excluding the
double quote characters.

<a name="modulepin" id="modulepin"></a>
### **2.3.9 Module_Pin**
A Module_Pin is the name of a module pin as given in the module data sheet. Most modules name their pins by row and
column, one or two letters followed by one or two digits, for example A3 or J10. Some modules, like ANNA, have
numbered pins, for example 19. A Module_Pin is not delimited by double quotes. Only the pins listed for the command
in question are accepted, and they differ between products.

<a name="list" id="list"></a>
### **2.3.10 List**
A List is a comma (,) separated list of items, where items can be any of the other data types. For example,
channel list is a list of integers, [1,6,11], inluding the two brackets characters. Example AT+UWCL=[1,6,11]

<a name="binary" id="binary"></a>
### **2.3.11 Binary**

The binary data starts with `\x01` (SOH - Start Of Header), following by the length of the data in two bytes format (UINT16) follwed by the binary data.
The binary data shall not be terminated with the normal `\x0D` (\r - Carriage Return).

The binary header is three bytes:
`{0x01(SOH Start Of Header), MSB_datalength, LSB_datalength}`

All commands and URC that use binary data are "complete" without the binary data, the binary data is sent directly after the AT command, in most case after the handle.

The AT command follows directly by the binary data, without any "," or "\r" or anything in between.

Example:
`AT+USPSWB=0{0x01,0x00,0x02,0xFF,0xEE}`
This command writes to socket 0, 2 bytes data the data is 0xFF 0xEE.
Note that the brackets { } should not be sent, only indicates the start and end of binary data.

Binary data for Socket, SPS and certificate upload all use the same Binary data format.


### **2.3.12 Buffered mode**
This is the default data mode, the data is read out after an event has been received. It is possible to stop and control the incoming data flow.
### **2.3.13 Direct mode**
In this mode the data is included in the received event, then data will be sent to the host as soon it is avaliable. It is not possible to stop the incoming data flow.
### **2.3.14 Transparent mode**
In this mode the data is sent and received without any AT commands, the limitation that this mode only works with a point-to-point connection.
### **2.3.14 Transparent mode persistent**
This is the same as transparent mode, but can be storted in flash and be active at startup.

<a name="general" id="general"></a>
# **3 General**

<a name="u_31-at-commands" id="u_31-at-commands"></a>
## **3.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT](#at) | Attention |
| [AT+CGMI](#atcgmi) | Manufacturer identification |
| [AT+GMI](#atgmi) | Manufacturer identification |
| [AT+CGMM](#atcgmm) | Model identification |
| [AT+GMM](#atgmm) | Model identification |
| [AT+CGMR](#atcgmr) | Software version identification |
| [AT+GMR](#atgmr) | Software version identification |
| [AT+CGSN](#atcgsn) | Serial number |
| [AT+GSN](#atgsn) | Serial number |
| [ATI](#ati) | Identification information |
| [AT+CSGT](#atcsgt) | Greeting Text |

<a name="at" id="at"></a>
### **3.1.1 AT - Attention**

Attention command that determines the presence of a Data Communication Equipment (DCE).


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT` | Attention command. |

<a name="atcgmi" id="atcgmi"></a>
### **3.1.2 AT+CGMI - Manufacturer identification**

Read a text string that identifies the manufacturer.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+CGMI` | Read manufacturer text string. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<manufacturer>` | Successful read response.<br>Note: The manufacturer string is returned without any response prefix.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| manufacturer | string | Manufacturer ("u-blox"). |

<a name="atgmi" id="atgmi"></a>
### **3.1.3 AT+GMI - Manufacturer identification**

Read a text string that identifies the manufacturer.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+GMI` | Read manufacturer text string. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<manufacturer>` | Successful read response.<br>Note: The manufacturer string is returned without any response prefix.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| manufacturer | string | Manufacturer ("u-blox"). |

<a name="atcgmm" id="atcgmm"></a>
### **3.1.4 AT+CGMM - Model identification**

Read a text string that identifies the device model.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+CGMM` | Read device model. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<device_model>` | Successful read response.<br>Note: The device_model string is returned without any response prefix.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| device\_model | string | Device model |

<a name="atgmm" id="atgmm"></a>
### **3.1.5 AT+GMM - Model identification**

Read a text string that identifies the device model.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+GMM` | Read device model. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<device_model>` | Successful read response.<br>Note: The device_model string is returned without any response prefix.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| device\_model | string | Device model |

<a name="atcgmr" id="atcgmr"></a>
### **3.1.6 AT+CGMR - Software version identification**

Read a text string that identifies the software version of the module.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+CGMR` | Read software version. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<version>` | Successful read response.<br>Note: The version string is returned without any response prefix.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| version | string | Version. |

<a name="atgmr" id="atgmr"></a>
### **3.1.7 AT+GMR - Software version identification**

Read a text string that identifies the software version of the module.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+GMR` | Read software version. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<version>` | Successful read response.<br>Note: The version string is returned without any response prefix.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| version | string | Version. |

<a name="atcgsn" id="atcgsn"></a>
### **3.1.8 AT+CGSN - Serial number**

Read the product serial number.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+CGSN` | Read serial number. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<serial_number>` | Successful read response.<br>Note: The serial_number string is returned without any response prefix.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| serial\_number | string | Serial number. |

<a name="atgsn" id="atgsn"></a>
### **3.1.9 AT+GSN - Serial number**

Read the product serial number.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+GSN` | Read serial number. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<serial_number>` | Successful read response.<br>Note: The serial_number string is returned without any response prefix.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| serial\_number | string | Serial number. |

<a name="ati" id="ati"></a>
### **3.1.10 ATI - Identification information**

Read identification information.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `ATI0` | Read type code. |
| `ATI9` | Read identification information. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<type_code>` | Successful read response.<br>Note: The type_code string is returned without any response prefix.<br> |
| `<application_version>,<unique_identifier>` | Successful read response.<br>Note: The application_version and unique_identifier strings are returned without any response prefix.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| type\_code | string | Type code for the module. |
| application\_version | string | Application version. |
| unique\_identifier | string | Unique identifier. |

<a name="atcsgt" id="atcsgt"></a>
### **3.1.11 AT+CSGT - Greeting Text**

Configures and activates/deactivates the greeting text.
The configuration change in the greeting text will be applied at the subsequent boot.
When active, the greeting text is sent at boot once. The default greeting text is +STARTUP.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+CSGT=<greeting_mode>[,<text>]` | Set the greeting text and mode.<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |
| `AT+CSGT?` | Read the greeting text. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+CSGT:<greeting_mode>,<text>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| greeting\_mode | enumerator | Valid values:<br>0: Turn off the greeting text.<br>1: Turn on the greeting text. |
| text | string | The greeting text.<br>Note: Can not be an empty string.<br><br><br>Valid length: 1..49 |

<a name="u_32-unsolicited-response-codes" id="u_32-unsolicited-response-codes"></a>
## **3.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+STARTUP](#startup) | Startup indication |

<a name="startup" id="startup"></a>
### **3.2.1 +STARTUP - Startup indication**

Indicates the startup of the device and that it is ready to receive commands.


**Syntax**<br>
```+STARTUP```


**Notes**<br>
The +STARTUP URC can be customized using the AT+CSGT command.

<a name="system" id="system"></a>
# **4 System**

System AT commands

<a name="u_41-at-commands" id="u_41-at-commands"></a>
## **4.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+CPWROFF](#atcpwroff) | Module switch off |
| [AT+USYBLV](#atusyblv) | Boot loader version |
| [AT+USYFWUS](#atusyfwus) | Firmware Update using serial port |
| [AT+USYBL](#atusybl) | Start the boot loader command line interface |
| [AT+USYFWUSP](#atusyfwusp) | Firmware Update using SPI |
| [AT+USYBLSP](#atusyblsp) | Start the boot loader command line interface on SPI |
| [AT&W](#atw) | Store current configuration |
| [AT+USYLA](#atusyla) | Local Address |
| [AT+USYFR](#atusyfr) | Factory Restore |
| [AT+USYDS](#atusyds) | Default Settings |
| [AT+USYUS](#atusyus) | Uart Settings |
| [AT+USYEC](#atusyec) | Error Code |
| [AT+USYEE](#atusyee) | Extended Error codes on/off |
| [AT+USYTU](#atusytu) | Set/Get system time in unix time format |
| [AT+USYHWP](#atusyhwp) | Host Wakeup Pin Configuration |
| [AT+USYTI](#atusyti) | AT Transport Interface |
| [ATE](#ate) | Echo On/Off |
| [ATS](#ats) | S-registers |
| [AT+UTMES](#atutmes) | Transparent mode escape sequence settings |

<a name="atcpwroff" id="atcpwroff"></a>
### **4.1.1 AT+CPWROFF - Module switch off**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+CPWROFF` | Reboot the DCE. |

<a name="atusyblv" id="atusyblv"></a>
### **4.1.2 AT+USYBLV - Boot loader version**

Read the version of the boot loader that started the module.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYBLV?` | Read the boot loader version. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USYBLV:<bootloader_version>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bootloader\_version | string | The version, a "d" after it for a debug build, e.g. "1.0.7d", or "unknown"<br>if the boot loader does not report it.<br> |

<a name="atusyfwus" id="atusyfwus"></a>
### **4.1.3 AT+USYFWUS - Firmware Update using serial port**

Start serial port firmware upgrade. The module will indicate that it is ready to receive
the new firmware by regularly sending the XModem start byte C until either an XModem transfer has started,
or a timeout has occurred



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYFWUS=<baud_rate>[,<flow_control>]` | Start firmware upgrade on the serial port with provided settings |
| `AT+USYFWUS` | Start firmware upgrade on the serial port with default settings, baudrate 115200 and no flow control |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| baud\_rate | integer | Baudrate<br><br>Valid values: 110..4000000<br><br>Default value: U_CONFIG_DEFAULT_BAUDRATE |
| flow\_control | integer | Valid values: 0 or 1<br><br>Default value: 0 |

<a name="atusybl" id="atusybl"></a>
### **4.1.4 AT+USYBL - Start the boot loader command line interface**

Force start of the boot loader. The boot loader will start at the defined baud rate.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYBL=<baud_rate>[,<flow_control>]` | Force start of the boot loader. |
| `AT+USYBL` | Force start of the boot loader with default settings. Baudrate 115200 and flow control off. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| baud\_rate | integer | Baudrate<br><br>Valid values: 110..4000000<br><br>Default value: U_CONFIG_DEFAULT_BAUDRATE |
| flow\_control | integer | Valid values: 0 or 1<br><br>Default value: 0 |

<a name="atusyfwusp" id="atusyfwusp"></a>
### **4.1.5 AT+USYFWUSP - Firmware Update using SPI**

Start firmware upgrade on the SPI interface, whichever interface the command is
sent on. The module reboots into the boot loader, which indicates that it is ready
to receive the new firmware by regularly sending the XModem start byte C until
either an XModem transfer has started, or a timeout has occurred.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYFWUSP` | Start firmware upgrade on the SPI interface. |

<a name="atusyblsp" id="atusyblsp"></a>
### **4.1.6 AT+USYBLSP - Start the boot loader command line interface on SPI**

Force start of the boot loader with the command line interface on the SPI
interface, whichever interface the command is sent on.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYBLSP` | Force start of the boot loader on the SPI interface. |

<a name="atw" id="atw"></a>
### **4.1.7 AT&W - Store current configuration**

Store the current configuration to flash


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT&W` | Write the current configuration to flash. The configuration is stored immediately when AT&W is issued. |

<a name="atusyla" id="atusyla"></a>
### **4.1.8 AT+USYLA - Local Address**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYLA=<interface_id>` | Get interface address |
| `AT+USYLA=<interface_id>,<address>` | Set interface address<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USYLA:<address>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| interface\_id | enumerator | Valid values:<br>0: Bluetooth<br>1: Wi-Fi station<br>2: Wi-Fi Access point |
| address | mac\_addr | MAC address of the interface id. If the address is set to 000000000000, the local address will be restored to factory-programmed value. The least significant bit of the first octet of the address must be 0. |

<a name="atusyfr" id="atusyfr"></a>
### **4.1.9 AT+USYFR - Factory Restore**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYFR` | The module is completely restored to factory defaults. All settings are reset to default values.<br>All certificates and Bluetooth bonding information will be removed.<br><br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |

<a name="atusyds" id="atusyds"></a>
### **4.1.10 AT+USYDS - Default Settings**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYDS` | Reset all settings to default values.<br>Certificates and Bluetooth bonding information will be left untouched.<br><br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |

<a name="atusyus" id="atusyus"></a>
### **4.1.11 AT+USYUS - Uart Settings**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYUS=<baud_rate>[,<flow_control>[,<change_after_confirm>]]` | Configure new UART settings that will be used after restart. Baudrates above 4000000 bps can be set, but are unsupported. If the flow_control parameter is omitted then no flow control will be used. If change_after_confirm is not provided the baudrate will be changed only after a store and reboot.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+USYUS?` | Reads current UART settings from the module |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USYUS:<baud_rate>,<flow_control>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| baud\_rate | integer | Baudrate<br><br>Valid values: 110..4000000<br><br>Default value: U_CONFIG_DEFAULT_BAUDRATE |
| flow\_control | integer | 0: (Factory default) No flow control<br>1: Use CTS/RTS flow control<br><br><br>Valid values: 0 or 1 |
| change\_after\_confirm | integer | 0: Switch baudrate after reboot. When set [AT&W](#atw) must be called.<br>1: Switch baudrate directly after status OK have been sent.<br><br><br>Valid values: 0 or 1 |

<a name="atusyec" id="atusyec"></a>
### **4.1.12 AT+USYEC - Error Code**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYEC?` | Read the last error code |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USYEC:<error_code>` | Latest error code |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| error\_code | integer | Error code |

<a name="atusyee" id="atusyee"></a>
### **4.1.13 AT+USYEE - Extended Error codes on/off**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYEE=<extended_errors>` | Enable or disable extended error codes<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+USYEE?` | Read extended error codes enabled/disabled |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USYEE:<extended_errors>` | Extended error codes setting |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| extended\_errors | enumerator | Extended error codes setting<br><br>Valid values:<br>0: (Factory default) Extended error codes will not be displayed<br>1: Extended error code will be displayed on every error |

<a name="atusytu" id="atusytu"></a>
### **4.1.14 AT+USYTU - Set/Get system time in unix time format**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYTU=<unix_time>` | Set system time of the module. |
| `AT+USYTU?` | Get system time of the module. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USYTU:<unix_time>` | Time in Unix time format |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| unix\_time | byte\_array | time as hex string in Unix time format, which is the number of seconds since 1970-01-01T00:00:00 (UTC) |

<a name="atusyhwp" id="atusyhwp"></a>
### **4.1.15 AT+USYHWP - Host Wakeup Pin Configuration**

Configures the functionality of the Host Wakeup pin. By default, the Host Wakeup pin is free to use as a gpio.
Setting the pin to "transparent_mode_indication" configures the Host Wakeup pin to indicate the transparent mode connection status.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYHWP=<pin_function>` | Configure the functionality of the Host Wakeup pin.<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |
| `AT+USYHWP?` | Read current Host Wakeup pin configuration. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USYHWP:<pin_function>` | Current Host Wakeup pin configuration. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| pin\_function | enumerator | Functionality of the Host Wakeup pin.<br>Set to "transparent_mode_indication" to indicate the transparent mode connection status.<br><br><br>Valid values:<br>0: Configure the Host Wakeup pin to be available to use as a GPIO (default).<br>1: Configure the Host Wakeup pin to indicate transparent mode connection status.<br><br>Default value: 0 |

<a name="atusyti" id="atusyti"></a>
### **4.1.16 AT+USYTI - AT Transport Interface**

Selects the interface the AT commands are sent on: UART or SPI. The command can be sent on either
interface, the new setting is used after the next reset.

With auto detect, the SPI host must do the SPI detect sequence at every reset to get SPI: hold CS low
during the reset, wait for the module to raise DRDY, clock SCLK, wait for DRDY to go low and release
CS. If the host does not do this, the module starts on the UART.

A host that always uses SPI should select spi. The module then starts on SPI after every reset, also
after a watchdog or crash reset, and the host does not need the detect sequence or control of the
reset pin. A host that always uses the UART can select uart, so the module does not drive DRDY (the
Host Wakeup pin) during detection at start up.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USYTI=<at_interface>` | Select the AT command interface.<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |
| `AT+USYTI?` | Read the configured AT command interface. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USYTI:<at_interface>` | The configured AT command interface. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| at\_interface | enumerator | Valid values:<br>0: At reset, use SPI if the host does the SPI detect sequence, otherwise the UART. This is the factory default.<br>1: Always use the UART. The module skips SPI detection and leaves the SPI pins free as GPIO.<br>2: Always use SPI. The host does not need the SPI detect sequence at reset.<br><br>Default value: 0 |

<a name="ate" id="ate"></a>
### **4.1.17 ATE - Echo On/Off**

This command configures whether or not the module echoes the characters received from the host.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `ATE0` | Set echo off<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `ATE1` | Set echo on<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `ATE?` | Read current echo setting |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<echo_on>` | Current echo setting |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| echo\_on | enumerator | Valid values:<br>0: Module does not echo the characters<br>1: (Factory default) Module echoes the characters |

<a name="ats" id="ats"></a>
### **4.1.18 ATS - S-registers**

Used to set different configuration parameters


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `ATS2=<escape_char>` | Write escape character. This settings change the decimal value of the escape character used by some modes, such as transparent mode for example, to detect an escape sequence and exit.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `ATS2?` | Read escape character |
| `ATS3=<line_term>` | Write line termination character. This setting changes the decimal value of the character recognized by the DCE from the DTE to terminate an incoming command line. It is also generated by the DCE as part of the header, trailer, and terminator for result codes and information text along with the S4 parameter. The previous value of S3 is used to determine the command line termination character for entry of the command line containing the S3 setting command. However, the result code issued shall use the value of S3 as set during the processing of the command line. For example, if S3 was previously set to 13 and the command line "ATS3=30" is issued, the command line shall be terminated with a CR, character (13), but the result code issued will use the character with the ordinal value 30 instead of the CR.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `ATS3?` | Read line termination character |
| `ATS4=<resp_format>` | Write response format character. This setting changes the decimal value of the character generated by the DCE as part of the header, trailer, and terminator for result codes and information text, along with the S3 parameter. If the value of S4 is changed in a command line, the result code issued in response to that command line will use the new value of S4.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `ATS4?` | Read response format character |
| `ATS5=<backspace>` | Writes backspace character. This setting changes the decimal value of the character recognized by the DCE as a request to delete from the command line, the immediately preceding character.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `ATS5?` | Read backspace character |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `<escape_char>` | Current escape character |
| `<line_term>` | Current line termination character |
| `<resp_format>` | Current response format character |
| `<backspace>` | Current backspace character |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| escape\_char | integer | Escape character. Factory default: 43<br><br>Valid values: 0..127 |
| line\_term | integer | Command line termination character. Factory default: 13<br><br>Valid values: 0..127 |
| resp\_format | integer | Response format character. Factory default: 10<br><br>Valid values: 0..127 |
| backspace | integer | Backspace character. Factory default: 8<br><br>Valid values: 0..127 |

<a name="atutmes" id="atutmes"></a>
### **4.1.19 AT+UTMES - Transparent mode escape sequence settings**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UTMES=<pre_timeout>,<post_timeout>,<escape_timeout>` | Configures the transparent mode escape sequence settings. |
| `AT+UTMES?` | Reads current transparent mode escape sequence settings. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UTMES:<pre_timeout>,<post_timeout>,<escape_timeout>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| pre\_timeout | integer | Minimum time (ms) of no data activity required before the escape sequence is sent. Factory default: 1000<br><br>Valid values: 50..5000 |
| post\_timeout | integer | Minimum time (ms) of no data activity required after the escape sequence is sent. Factory default: 1000<br><br>Valid values: 50..5000 |
| escape\_timeout | integer | Maximum time interval (ms) between escape characters. Factory default: 200<br><br>Valid values: 50..5000 |

<a name="bluetooth" id="bluetooth"></a>
# **5 Bluetooth**

Bluetooth commands

NORA-W56X supports up to 4 connections as BLE central and 2 as peripheral.


<a name="u_51-at-commands" id="u_51-at-commands"></a>
## **5.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UBTM](#atubtm) | Bluetooth Mode |
| [AT+UBTC](#atubtc) | Bluetooth Connect |
| [AT+UBTP](#atubtp) | Bluetooth Persistent |
| [AT+UBTPR](#atubtpr) | Bluetooth Persistent Remove |
| [AT+UBTPL](#atubtpl) | Bluetooth Persistent List |
| [AT+UBTDC](#atubtdc) | Bluetooth Disconnect |
| [AT+UBTLN](#atubtln) | Bluetooth Local Name |
| [AT+UBTD](#atubtd) | Bluetooth Discovery |
| [AT+UBTBGD](#atubtbgd) | Bluetooth Background Discovery |
| [AT+UBTBGDS](#atubtbgds) | Bluetooth Background Discovery Stop |
| [AT+UBTDFD](#atubtdfd) | Bluetooth Discovery Data Filter |
| [AT+UBTRSS](#atubtrss) | Bluetooth RSSI |
| [AT+UBTCL](#atubtcl) | Bluetooth Connection List |
| [AT+UBTCST](#atubtcst) | Bluetooth Connection Status |
| [AT+UBTA](#atubta) | Read which advertisements are currently running |
| [AT+UBTADL](#atubtadl) | Bluetooth Advertisement Data Legacy |
| [AT+UBTADLC](#atubtadlc) | Bluetooth Advertising Data Legacy Clear |
| [AT+UBTADE](#atubtade) | Bluetooth Advertising Data Extended |
| [AT+UBTADEC](#atubtadec) | Bluetooth Advertising Data Extended Clear |
| [AT+UBTAES](#atubtaes) | Bluetooth Advertisement Extended Settings |
| [AT+UBTAES0](#atubtaes0) | Bluetooth Advertisement Extended Interval |
| [AT+UBTAES1](#atubtaes1) | Bluetooth Advertisement Extended PHY |
| [AT+UBTAE](#atubtae) | Bluetooth Advertise Extended |
| [AT+UBTAED](#atubtaed) | Bluetooth Advertise Extended Disable |
| [AT+UBTASD](#atubtasd) | Bluetooth Advertisement Scan Data |
| [AT+UBTASDC](#atubtasdc) | Bluetooth Scan Data Clear |
| [AT+UBTAL](#atubtal) | Bluetooth Advertise Legacy Enable |
| [AT+UBTALD](#atubtald) | Bluetooth Advertise Legacy Disable |
| [AT+UBTAD](#atubtad) | Bluetooth Directed Advertisement |
| [AT+UBTADD](#atubtadd) | Bluetooth Advertise Directed Disable |
| [AT+UBTCS](#atubtcs) | Bluetooth Connection Settings |
| [AT+UBTALS](#atubtals) | Bluetooth Advertisement Legacy Settings |
| [AT+UBTSS](#atubtss) | Bluetooth Scan Settings |
| [AT+UBTIOC](#atubtioc) | Bluetooth I/O Capabilities |
| [AT+UBTFPK](#atubtfpk) | Fixed BLE passkey |
| [AT+UBTBSM](#atubtbsm) | Bluetooth Bond Security Mode |
| [AT+UBTPM](#atubtpm) | Bluetooth Pairing Mode |
| [AT+UBTUC](#atubtuc) | Bluetooth User Confirmation |
| [AT+UBTUPE](#atubtupe) | User passkey entry |
| [AT+UBTB](#atubtb) | Bluetooth Bond |
| [AT+UBTUB](#atubtub) | Bluetooth Unbond |
| [AT+UBTBDL](#atubtbdl) | Bluetooth Bonded Devices List |
| [AT+UBTDIS](#atubtdis) | Bluetooth Device Information Service |
| [AT+UBTPHYR](#atubtphyr) | Bluetooth PHY Request |
| [AT+UBTMOP](#atubtmop) | Bluetooth Max Output Power |
| [AT+UBTMOPC](#atubtmopc) | Bluetooth Max Output Power Clear |

<a name="atubtm" id="atubtm"></a>
### **5.1.1 AT+UBTM - Bluetooth Mode**

Set and read Bluetooth Mode.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTM=<mode>` | Set Bluetooth Mode.<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |
| `AT+UBTM?` | Read Bluetooth Mode. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTM:<mode>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mode | enumerator | Valid values:<br>0: Disabled.<br>1: Bluetooth Low Energy Central.<br>In this mode, starting advertisements, direct advertisements and other functions associated<br>with the Peripheral role is not possible.<br><br>2: Bluetooth Low Energy Peripheral.<br>In this mode, initiating connections, discovery and other functions associated with<br>the Central role is not possible.<br><br>3: Bluetooth Low Energy Simultaneous Central and Peripheral. This is the factory default. |

<a name="atubtc" id="atubtc"></a>
### **5.1.2 AT+UBTC - Bluetooth Connect**

Make an ACL connection to a remote device with defined protocol type. Unsolicited events [+UEBTC](#uebtc) or [+UEBTDC](#uebtdc) will be sent out to confirm the connection establishment.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTC=<bd_addr>` | Initiate connection. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |

<a name="atubtp" id="atubtp"></a>
### **5.1.3 AT+UBTP - Bluetooth Persistent**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTP=<bd_addr>,<connect_sps>` | Configure an ACL link with automatic re-connection. As opposed to [AT+UBTC](#atubtc), this command will not initiate a connection directly but is used for storing a connection configuration persistently so that the link is automatically setup on boot.<br>See also [AT+USOP](#atusop)<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTP:<config_id>` | Successful write response, returning a configuration id identifying the configuration |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| connect\_sps | integer | Should start a SPS connection when ACL link is up.<br>Integer Boolean flag  0 = No, 1 = Yes<br><br><br>Valid values: 0 or 1 |
| config\_id | integer | Configuration id<br><br>Valid values: 200 only |

<a name="atubtpr" id="atubtpr"></a>
### **5.1.4 AT+UBTPR - Bluetooth Persistent Remove**

Remove a Persistent Bluetooth Connection configuration


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTPR=<config_id>` | Removes a persistent bluetooth connection configuration<br><br>Notes:<br>The corresponding link will be automatically disconnected<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| config\_id | integer | Configuration id<br><br>Valid values: 200 only |

<a name="atubtpl" id="atubtpl"></a>
### **5.1.5 AT+UBTPL - Bluetooth Persistent List**

List all configured persistent bluetooth connections


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTPL?` | List the currently configured Persistent Bluetooth Connections |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTPL:<config_id>,<bd_addr>,<connect_sps>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| config\_id | integer | Configuration id<br><br>Valid values: 200 only |
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| connect\_sps | integer | Should start a SPS connection when ACL link is up.<br>Integer Boolean flag  0 = No, 1 = Yes<br><br><br>Valid values: 0 or 1 |

<a name="atubtdc" id="atubtdc"></a>
### **5.1.6 AT+UBTDC - Bluetooth Disconnect**

Used to close an ACL connection.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTDC=<conn_handle>` | Close an existing ACL connection. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of the Bluetooth low energy connection. |

<a name="atubtln" id="atubtln"></a>
### **5.1.7 AT+UBTLN - Bluetooth Local Name**

Set the BLE local name used in the default scan response data and in the Generic Access Profile service.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTLN=<device_name>` | Writes the local Bluetooth device name.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTLN?` | Reads the local Bluetooth device name. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTLN:<device_name>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| device\_name | string | Default local name is the MODEL-xxxxxx where xxxxxx are the last 3 bytes of the device MAC address in hexadecimal format. If the local name is set to "" it is cleared but will revert to the default name after a restart.<br><br>Valid length: 0..29 |

<a name="atubtd" id="atubtd"></a>
### **5.1.8 AT+UBTD - Bluetooth Discovery**

Performs a discovery procedure to find any advertising devices in the vicinity.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTD` | Start discovery using default parameters |
| `AT+UBTD=<discovery_type>[,<discovery_mode>[,<discovery_length>]]` | Start discovery. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTD:<bd_addr>,<rssi>,<device_name>,<data_type>,<data>` | This response is sent for every found device. If no name is found, <device_name> is an empty string, if <mode> is set to Active, both Scan responses and Advertisements will be shown. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| rssi | integer | Received signal strength in dBm. |
| device\_name | string | Name of the discovered device. |
| data\_type | enumerator | Type of advertising data received.<br><br>Valid values:<br>0: Scan response data.<br>1: Advertise data.<br>2: Extended advertise data. |
| data | byte\_array | Complete advertise/scan response data received from the remote device. |
| discovery\_type | enumerator | Valid values:<br>0: Displays all found devices; devices can be displayed multiple times.<br>1: Displays all found devices; each device is displayed only once.<br>2: Filter discovery results using the configured data filters. Only devices matching a data filter configured with [AT+UBTDFD](#atubtdfd) will be reported. Devices can be displayed multiple times.<br>3: Filter discovery results using the configured data filters. Only devices matching a data filter configured with [AT+UBTDFD](#atubtdfd) will be reported. Each device is displayed only once. |
| discovery\_mode | enumerator | Valid values:<br>0: Active discovery.<br>1: Passive, no scan response data will be received.<br><br>Default value: 0 |
| discovery\_length | integer | Timeout measured in milliseconds. Time range: 10 ms - 40 s<br><br>Valid values: 10..40000<br><br>Default value: 5000 |

<a name="atubtbgd" id="atubtbgd"></a>
### **5.1.9 AT+UBTBGD - Bluetooth Background Discovery**

Start a background discovery. Use [AT+UBTSS](#atubtss) to configure the device to connect to directed advertisements during scanning. If only interested in connecting to directed advertisements, use [AT+UBTSS](#atubtss) together with output_events disabled to not output discovery events.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTBGD` | Start background discovery |
| `AT+UBTBGD=<discovery_type>[,<discovery_mode>[,<output_events>]]` | Start background discovery |
| `AT+UBTBGD?` | Read background discovery configuration. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTBGD:<discovery_state>` | Successful read response when background discovery is not active. |
| `+UBTBGD:<discovery_state>,<discovery_type>,<discovery_mode>,<output_events>,<connect_to_directed_advertisements>` | Successful read response when background discovery is active. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| discovery\_type | enumerator | Valid values:<br>0: Displays all found devices; devices can be displayed multiple times.<br>1: Displays all found devices; each device is displayed only once.<br>2: Filter discovery results using the configured data filters. Only devices matching a data filter configured with [AT+UBTDFD](#atubtdfd) will be reported. Devices can be displayed multiple times.<br>3: Filter discovery results using the configured data filters. Only devices matching a data filter configured with [AT+UBTDFD](#atubtdfd) will be reported. Each device is displayed only once. |
| discovery\_mode | enumerator | Valid values:<br>0: Active discovery.<br>1: Passive, no scan response data will be received.<br><br>Default value: 0 |
| output\_events | enumerator | Valid values:<br>0: Disable output events during background discovery<br>1: Enable output events during background discovery |
| discovery\_state | enumerator | Valid values:<br>0: Background discovery is not active<br>1: Background discovery is active |
| connect\_to\_directed\_advertisements | enumerator | Valid values:<br>0: Connect to directed advertisements during background discovery disabled<br>1: Connect to directed advertisements during background discovery enabled |

<a name="atubtbgds" id="atubtbgds"></a>
### **5.1.10 AT+UBTBGDS - Bluetooth Background Discovery Stop**

Stop background discovery.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTBGDS` | Stop background discovery |

<a name="atubtdfd" id="atubtdfd"></a>
### **5.1.11 AT+UBTDFD - Bluetooth Discovery Data Filter**

Configure advertising data filters for BLE discovery. When discovery is started with discovery_type set to data_filter, only devices whose advertising data matches a configured filter entry will be reported.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTDFD=<data_filter_index>,<ad_type>,<data_filter>` | Set a data filter entry at the specified index.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTDFD=<data_filter_index>` | Read the data filter entry at the specified index. |
| `AT+UBTDFD?` | Read all configured data filter entries. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTDFD:<data_filter_index>,<ad_type>,<data_filter>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| data\_filter\_index | integer | Index of the data filter entry (0-based).<br><br>Valid values: 0..9 |
| ad\_type | integer | Advertising Data type to filter on (e.g. 0x09 for Complete Local Name).<br><br>Valid values: 0..255 |
| data\_filter | byte\_array | Data pattern to match within the advertising data of the specified AD type.<br><br>Valid length: 0..10 |

<a name="atubtrss" id="atubtrss"></a>
### **5.1.12 AT+UBTRSS - Bluetooth RSSI**

Returns the current received RSSI for a specified Bluetooth connection.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTRSS=<conn_handle>` | Returns the current RSSI for a specified Bluetooth connection. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTRSS:<rssi>` | Successful response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of the Bluetooth low energy connection. |
| rssi | integer | Received signal strength in dBm. |

<a name="atubtcl" id="atubtcl"></a>
### **5.1.13 AT+UBTCL - Bluetooth Connection List**

List all active Bluetooth low energy ACl connections.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTCL` | List all Bluetooth low energy ACL connections. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTCL:<conn_handle>,<bd_addr>` | Sent for every connection. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of the Bluetooth low energy connection. |
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |

<a name="atubtcst" id="atubtcst"></a>
### **5.1.14 AT+UBTCST - Bluetooth Connection Status**

Read negotiated properties of a Bluetooth low energy ACL connection.
Some of the properties are a result of negotiation when a connection is set up, and this command gives the possibility
to see what properties the connection actually uses.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTCST=<conn_handle>` | Read all properties of an existing Bluetooth low energy ACL connection. |
| `AT+UBTCST=<conn_handle>,<prop_id>` | Read a specific property of an existing Bluetooth low energy ACL connection. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTCST:<prop_id>,<status_val>` | One response for each prop_id. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of the Bluetooth low energy connection. |
| prop\_id | enumerator | Valid values:<br>0: Connection interval used on this connection.<br> Range: 6 to 3200<br> Time = status_val * 1.25 ms<br> Time range: 7.5 ms to 4000 ms<br><br>1: Peripheral latency for the connection in number of connection events. Range: 0 to 499<br>2: Supervision timeout (in ms) for this connection. Range: 100 ms to 32000 ms<br>3: MTU size for this connection.<br>4: Data Channel TX PDU Payload Length.<br>5: Data Channel RX PDU Payload Length.<br>6: Data Length Extension state. 0: Data Length Extension Off \ 1: Data Length Extension On<br>7: Local role in this connection. 1: Low Energy Central \ 2: Low Energy Peripheral<br>8: TX Phy used in this connection<br>Bit 0: 1 Mbps<br>Bit 1: 2 Mbps<br>Bit 2: Coded<br><br>9: RX Phy used in this connection<br>Bit 0: 1 Mbps<br>Bit 1: 2 Mbps<br>Bit 2: Coded<br> |
| status\_val | integer | Value of the preceding property. |

<a name="atubta" id="atubta"></a>
### **5.1.15 AT+UBTA - Read which advertisements are currently running**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTA?` | Read the current advertisements |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTA:<legacy_adv>,<directed_adv>,<extended_adv_list>` | Successful read |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| legacy\_adv | enumerator | Valid values:<br>0: Legacy Advertisement Not Running<br>1: Legacy Advertisement Running |
| directed\_adv | enumerator | Valid values:<br>0: Directed Advertisement Not Running<br>1: Directed Advertisement Running |
| extended\_adv\_list | int\_list | List of indexes currently being used for extended advertisements<br><br>Valid length: 0 or 1 |

<a name="atubtadl" id="atubtadl"></a>
### **5.1.16 AT+UBTADL - Bluetooth Advertisement Data Legacy**

Command for setting custom legacy advertise data and advertiser type in Bluetooth low energy
the maximum length of custom advertise data depends on advertiser type, 28 bytes for connectable advertisers and 31 bytes for none-connectable.
For connectable advertiser (with adv_type == 0), any custom advertising data will be appended to the default mandatory flags field.
it is optional to provide advertiser type. If omitted, the advertiser type is connectable and scannable (0)
Note that the AT command [AT+UBTD](#atubtd) supports scan modes that can be used to see the complete advertising data.
This is useful when testing the advertise data set with the AT+UBTALD. By default, the service UUID for the u-blox Serial Port Service is part of the advertising data.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTADL=<adv_data>[,<adv_type>]` | Write custom advertising data and advertiser type.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTADL?` | Read custom advertising data and advertiser type. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTADL:<adv_data>,<adv_type>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| adv\_data | byte\_array | Valid length: 3..31 |
| adv\_type | enumerator | type of legacy advertisement<br><br>Valid values:<br>0: Connectable and Scannable<br>1: Non-Connectable Scannable<br>2: Non-Connectable Non-Scannable<br><br>Default value: 0 |

<a name="atubtadlc" id="atubtadlc"></a>
### **5.1.17 AT+UBTADLC - Bluetooth Advertising Data Legacy Clear**

Clear the custom advertise data, i.e.use the default value when advertising


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTADLC` | Clear the custom legacy advertise data. |

<a name="atubtade" id="atubtade"></a>
### **5.1.18 AT+UBTADE - Bluetooth Advertising Data Extended**

Command for setting extended advertising data in Bluetooth low energy and advertisment type (if provided).
For connectable advertiser, its maximum advertisement data is 229-3 bytes and
any custom advertising data will be appended to the default mandatory flags field;
For none-connectable advertiser, its maximu advertisement data is 229 bytes and no
mandatory flags field will be appened in its custom advertisement data.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTADE=<index>,<adv_data>[,<ext_adv_type>]` | Write custom advertising data for configuration index.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTADE=<index>` | Read custom advertising data for configuration index. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTADE:<index>,<adv_data>,<ext_adv_type>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| index | integer | Valid values: 0 only |
| adv\_data | byte\_array | Valid length: 3..229 |
| ext\_adv\_type | enumerator | type of extended advertisement<br><br>Valid values:<br>0: Connectable<br>1: Non-Connectable<br><br>Default value: 0 |

<a name="atubtadec" id="atubtadec"></a>
### **5.1.19 AT+UBTADEC - Bluetooth Advertising Data Extended Clear**

Clear the custom extended advertise data, i.e. use to the default value during extended advertising


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTADEC=<index>` | Clear the extended advertise data for the specified index. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| index | integer | Valid values: 0 only |

<a name="atubtaes" id="atubtaes"></a>
### **5.1.20 AT+UBTAES - Bluetooth Advertisement Extended Settings (obsolete)**

Get and Set Advertisement Extended Settings.

> **Obsolete:** This AT command is replaced by [AT+UBTAES0](#atubtaes0) and will be removed in a future release.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTAES=<index>,<advertisement_interval_minimum>,<advertisement_interval_maximum>` | Configure advertisement parameters for extended advertisements on the specified index.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTAES=<index>` | Read advertisement parameters for extended advertisements on the specified index. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTAES:<index>,<advertisement_interval_minimum>,<advertisement_interval_maximum>` | Successful read of extended advertisement configuration. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| index | integer | Valid values: 0 only |
| advertisement\_interval\_minimum | integer | Advertising interval minimum (must be <= Advertising interval maximum. <br> Default: 1600.<br> Calculation: advertisement_interval_minimum * 0.625 ms)<br><br>Valid values: 32..16384<br><br>Default value: 1600 |
| advertisement\_interval\_maximum | integer | Advertising interval maximum (must be >= Advertising interval minimum. <br> Default: 2000.<br> Calculation: advertisement_interval_maximum * 0.625 ms)<br><br>Valid values: 32..16384<br><br>Default value: 2000 |

<a name="atubtaes0" id="atubtaes0"></a>
### **5.1.21 AT+UBTAES0 - Bluetooth Advertisement Extended Interval**

Get and Set the advertising interval of the extended advertisements.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTAES0=<index>,<advertisement_interval_minimum>,<advertisement_interval_maximum>` | Set the advertising interval of the extended advertisements on the specified index.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTAES0=<index>` | Read the advertising interval of the extended advertisements on the specified index. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTAES0:<index>,<advertisement_interval_minimum>,<advertisement_interval_maximum>` | Successful read of the extended advertising interval. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| index | integer | Valid values: 0 only |
| advertisement\_interval\_minimum | integer | Advertising interval minimum (must be <= Advertising interval maximum. <br> Default: 1600.<br> Calculation: advertisement_interval_minimum * 0.625 ms)<br><br>Valid values: 32..16384<br><br>Default value: 1600 |
| advertisement\_interval\_maximum | integer | Advertising interval maximum (must be >= Advertising interval minimum. <br> Default: 2000.<br> Calculation: advertisement_interval_maximum * 0.625 ms)<br><br>Valid values: 32..16384<br><br>Default value: 2000 |

<a name="atubtaes1" id="atubtaes1"></a>
### **5.1.22 AT+UBTAES1 - Bluetooth Advertisement Extended PHY**

Get and Set the PHY of the extended advertisements.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTAES1=<index>,<adv_ext_phy>` | Set the PHY used by the extended advertisements on the specified index.<br>If the extended advertisements are running, they are restarted with the new PHY.<br><br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTAES1=<index>` | Read the PHY used by the extended advertisements on the specified index. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTAES1:<index>,<adv_ext_phy>` | Successful read of the extended advertisement PHY. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| index | integer | Valid values: 0 only |
| adv\_ext\_phy | enumerator | Valid values:<br>0: Primary advertising channel on LE 1M PHY and secondary advertising channel on LE 2M PHY.<br>1: Primary and secondary advertising channels on LE 1M PHY.<br>2: Primary and secondary advertising channels on LE Coded PHY. The coding (S=8 or S=2) is chosen by the module's Bluetooth controller.<br>3: Primary and secondary advertising channels on LE Coded PHY, requiring S=8 coding (125 kbps).<br>4: Primary and secondary advertising channels on LE Coded PHY, requiring S=2 coding (500 kbps).<br><br>Default value: 0 |

<a name="atubtae" id="atubtae"></a>
### **5.1.23 AT+UBTAE - Bluetooth Advertise Extended**

Start extended advertisement for the specified configuration


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTAE=<indexes_to_advertise>` | Start advertisements for the specified index(es).<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| indexes\_to\_advertise | int\_list | Valid length: 1 or 2 |

<a name="atubtaed" id="atubtaed"></a>
### **5.1.24 AT+UBTAED - Bluetooth Advertise Extended Disable**

Stop extended advertisements


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTAED` | Stop any running extended advertisements |
| `AT+UBTAED=<index>` | Stop extended advertisements for the specified index<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| index | integer | Valid values: 0 only |

<a name="atubtasd" id="atubtasd"></a>
### **5.1.25 AT+UBTASD - Bluetooth Advertisement Scan Data**

Command for setting custom scan response data in Bluetooth low energy. Any custom scan response data will override the default scan response data. By default, the local name is part of the scan response data.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTASD=<scan_rsp_data>` | Write custom scan response data.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTASD?` | Read custom scan response data. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTASD:<scan_rsp_data>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| scan\_rsp\_data | byte\_array | Valid length: 1..31 |

<a name="atubtasdc" id="atubtasdc"></a>
### **5.1.26 AT+UBTASDC - Bluetooth Scan Data Clear**

Clear the custom scan response data, i.e. use the default value when advertising


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTASDC` | Clear the custom scan response data. |

<a name="atubtal" id="atubtal"></a>
### **5.1.27 AT+UBTAL - Bluetooth Advertise Legacy Enable**

Start legacy advertisement if not started


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTAL` | Start legacy advertisement if not started.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTAL=<max_connection>` | Start legacy advertisement if not started with setting the maximum peripheral connections.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| max\_connection | integer | Valid values: 1 or 2 |

<a name="atubtald" id="atubtald"></a>
### **5.1.28 AT+UBTALD - Bluetooth Advertise Legacy Disable**

Stop legacy advertisement if started


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTALD` | Stop legacy advertisement if started.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |

<a name="atubtad" id="atubtad"></a>
### **5.1.29 AT+UBTAD - Bluetooth Directed Advertisement**

Start a directed advertisement to a given Bluetooth Address


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTAD=<bd_addr>[,<timeout>]` | Starts directed advertisements to Bluetooth Address.<br>By default the timeout is 1280 ms, and uses High Duty Cycle Advertising. A timeout greater than this will result in<br>Low Duty Cycle Advertising as High Duty Cycle Advertising has a limited use of only 1280 ms. Setting timeout to 0 will let the<br>device advertise indefinitely in Low Duty Cycle mode.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| timeout | integer | Timeout for Directed Advertisements.<br><br>Default value: 1280 |

<a name="atubtadd" id="atubtadd"></a>
### **5.1.30 AT+UBTADD - Bluetooth Advertise Directed Disable**

Stop any ongoing directed advertisement


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTADD` | Stop directed advertisements.<br> |

<a name="atubtcs" id="atubtcs"></a>
### **5.1.31 AT+UBTCS - Bluetooth Connection Settings**

Get and set connection related settings


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTCS0=<connection_interval_minimum>` | Write connection interval minimum.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTCS0?` | Read Connection Interval minium. |
| `AT+UBTCS1=<connection_interval_maximum>` | Write connection interval maximum.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTCS1?` | Read Connection Interval maximum. |
| `AT+UBTCS2=<connection_peripheral_latency>` | Write connection peripheral latency.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTCS2?` | Read connection peripheral latency. |
| `AT+UBTCS3=<connection_linkloss_timeout>` | Write connection linkloss timeout.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTCS3?` | Read connection linkloss timeout. |
| `AT+UBTCS4=<preferred_tx_phy>` | Write Preferred TX PHY.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTCS4?` | Read Preferred TX PHY. |
| `AT+UBTCS5=<preferred_rx_phy>` | Write Preferred RX PHY.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTCS5?` | Read Preferred RX PHY. |
| `AT+UBTCS?` | Read all Bluetooth Configuration param values. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTCS0:<connection_interval_minimum>` | Successful read of connection interval minimum. |
| `+UBTCS1:<connection_interval_maximum>` | Successful read of connection interval maximum. |
| `+UBTCS2:<connection_peripheral_latency>` | Successful read of connection peripheral latency. |
| `+UBTCS3:<connection_linkloss_timeout>` | Successful read of connection linkloss timeout. |
| `+UBTCS4:<preferred_tx_phy>` | Successful read of Preferred TX PHY. |
| `+UBTCS5:<preferred_rx_phy>` | Successful read of Preferred RX PHY. |
| `+UBTCS:<param>,<value>` | Successful read response for AT+UBTCS. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| connection\_interval\_minimum | integer | Connection interval minimum (must be <= Connection interval maximum). Final results will be a result of negotiation between devices.<br> Default: 24.<br> Calculation: connection_interval_minimum * 1.25. ms<br><br>Valid values: 6..3200<br><br>Default value: 24 |
| connection\_interval\_maximum | integer | Connection interval maximum (must be >= Connection interval minimum). Final results will be a result of negotiation between devices.<br> Default: 40.<br> Calculation: connection_interval_maximum * 1.25 ms.<br><br>Valid values: 6..3200<br><br>Default value: 40 |
| connection\_peripheral\_latency | integer | Connection peripheral latency.<br> Default: 0<br> Calculation: Number of connection events.<br><br>Valid values: 0..500<br><br>Default value: 0 |
| connection\_linkloss\_timeout | integer | Connection linkloss timeout.<br> Default: 2000<br> Calculation: connection_linkloss_timeout ms<br><br>Valid values: 100..32000<br><br>Default value: 2000 |
| preferred\_tx\_phy | integer | Preferred Transmitter PHY<br>0: Let other side decide<br>OR a bit field with bits:<br>Bit 0: 1 Mbps preferred<br>Bit 1: 2 Mbps preferred<br>Bit 2: Coded PHY<br>Bit 3: Coded PHY type. 0: Use S8 coding, 1: Use S2 coding<br><br>Valid values: 0..15<br><br>Default value: 0 |
| preferred\_rx\_phy | integer | Preferred PHY for Receiver<br>0: Let other side decide<br>OR a bit field with bits:<br>Bit 0: 1 Mbps preferred<br>Bit 1: 2 Mbps preferred<br>Bit 2: Coded PHY<br><br>Valid values: 0..15<br><br>Default value: 0 |
| param | enumerator | Connection parameter.<br><br>Valid values:<br>0: Connection interval minimum.<br>1: Connection interval maximum.<br>2: Connection peripheral latency.<br>3: Connection linkloss timeout.<br>4: Preferred Transmitter PHY<br>5: Preferred Receiver PHY |
| value | integer | Value of connection parameter.<br><br>Valid values: 0..65535 |

<a name="atubtals" id="atubtals"></a>
### **5.1.32 AT+UBTALS - Bluetooth Advertisement Legacy Settings**

Get and Set Advertisement Legacy Settings.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTALS=<advertisement_interval_minimum>,<advertisement_interval_maximum>` | Configure advertisement parameters for legacy advertisements<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTALS?` | Read advertisement parameters for legacy advertisements |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTALS:<advertisement_interval_minimum>,<advertisement_interval_maximum>` | Successful read of advertisement configuration. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| advertisement\_interval\_minimum | integer | Advertising interval minimum (must be <= Advertising interval maximum. <br> Default: 1600.<br> Calculation: advertisement_interval_minimum * 0.625 ms)<br><br>Valid values: 32..16384<br><br>Default value: 1600 |
| advertisement\_interval\_maximum | integer | Advertising interval maximum (must be >= Advertising interval minimum. <br> Default: 2000.<br> Calculation: advertisement_interval_maximum * 0.625 ms)<br><br>Valid values: 32..16384<br><br>Default value: 2000 |

<a name="atubtss" id="atubtss"></a>
### **5.1.33 AT+UBTSS - Bluetooth Scan Settings**

Get and Set Scan Settings.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTSS0=<scan_interval>` | Write scan interval.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTSS0?` | Read scan Interval. |
| `AT+UBTSS1=<scan_window>` | Write scan window.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTSS1?` | Read scan Interval. |
| `AT+UBTSS2=<connect_to_directed_adv>` | Enable or disable connecting to directed advertisements during scanning.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTSS2?` | Read connect to directed advertisements setting. |
| `AT+UBTSS3=<scan_phy>` | Set the PHYs on which the module listens for advertisements, when scanning and when connecting.<br>The connection starts on the PHY the peer advertises on. Use AT+UBTPHYR to change it after connecting.<br>The new value is used the next time scanning or connecting is started.<br><br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTSS3?` | Read the PHY used for scanning and for initiating connections. |
| `AT+UBTSS?` | Read all scanning parameter setting values. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTSS0:<scan_interval>` | Successful read of scan interval. |
| `+UBTSS1:<scan_window>` | Successful read of scan window. |
| `+UBTSS2:<connect_to_directed_adv>` | Successful read response. |
| `+UBTSS3:<scan_phy>` | Successful read response. |
| `+UBTSS:<scan_param>,<value>` | Successful read response for AT+UBTSS?. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| scan\_interval | integer | Scan interval (must be >= Scan window. <br> Default: 160.<br> Calculation: scan_interval * 0.625 ms)<br><br>Valid values: 16..16384<br><br>Default value: 160 |
| scan\_window | integer | Scan window (must be <= Scan interval. <br> Default: 128.<br> Calculation: scan_interval * 0.625 ms)<br><br>Valid values: 16..16384<br><br>Default value: 128 |
| connect\_to\_directed\_adv | integer | Enable (1) or disable (0) connecting to directed advertisements during scanning. Default: 0.<br><br>Valid values: 0 or 1<br><br>Default value: 0 |
| scan\_phy | enumerator | Valid values:<br>0: Listen on LE 1M PHY only. Also finds devices that use LE 2M PHY on the secondary advertising channel.<br>1: Listen on both LE 1M PHY and LE Coded PHY.<br>2: Listen on LE Coded PHY only.<br><br>Default value: 0 |
| scan\_param | enumerator | Scan parameter.<br><br>Valid values:<br>0: Scan interval.<br>1: Scan window.<br>2: Connect to directed advertisements during scanning.<br>3: PHY used for scanning and for initiating connections. |
| value | integer | Value of scan parameter.<br><br>Valid values: 0..65535 |

<a name="atubtioc" id="atubtioc"></a>
### **5.1.34 AT+UBTIOC - Bluetooth I/O Capabilities**

Set Bluetooth I/O Capabilities, this impacts the possible bonding procedure between devices.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTIOC=<io_cap>` | Set I/O Capabilities<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTIOC?` | Read I/O Capabilities |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTIOC:<io_cap>` | Successful read response for AT+UBTIOC?. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| io\_cap | enumerator | Valid values:<br>0: Set I/O Capabilities to No Input No Output.<br>1: Set I/O Capabilities to Display Only.<br>2: Set I/O Capabilities to Display Yes/No<br>3: Set I/O Capabilities to Keyboard Only.<br>4: Set I/O Capabilities to Keyboard Display.<br><br>Default value: 0 |

<a name="atubtfpk" id="atubtfpk"></a>
### **5.1.35 AT+UBTFPK - Fixed BLE passkey**

Select a random or a fixed passkey for BLE pairing. By default a
random passkey is used for each pairing. A fixed passkey can be used
by devices that cannot display a passkey, for example by printing it
on a label. A fixed passkey reduces pairing security, as the same
passkey is used for every pairing.
In fixed mode, [+UEBTUPD](#uebtupd) is not sent during pairing; the
passkey is never output. The read command returns only the mode.
Not supported on all modules yet; where it is not supported, the
command returns ERROR.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTFPK=<passkey_mode>[,<passkey>]` | Set random or fixed passkey mode. The passkey is required when<br>the passkey mode is fixed and not allowed when the passkey mode<br>is random. The passkey is write-only and is never returned.<br><br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTFPK?` | Read the passkey mode. The passkey is not returned. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTFPK:<passkey_mode>` | Current passkey mode. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| passkey\_mode | enumerator | Valid values:<br>0: Use a random passkey for each pairing.<br>1: Use the configured fixed passkey.<br><br>Default value: 0 |
| passkey | integer | Fixed passkey, valid from 0 to 999999. Required when the passkey<br>mode is fixed, not allowed when the passkey mode is random.<br>Write-only; it is never returned.<br><br><br>Valid values: 0..999999 |

<a name="atubtbsm" id="atubtbsm"></a>
### **5.1.36 AT+UBTBSM - Bluetooth Bond Security Mode**

Set the minimum security mode required when bonding. This command works together with [AT+UBTIOC](#atubtioc) to determine the bonding procedure used.
The module will try to use the highest level possible based on the settings of this command, [AT+UBTIOC](#atubtioc) and the capabilities of the remote device.
If the remote device does not support the required security level, the bonding procedure will fail.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTBSM=<security_mode>` | Writes the security mode<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTBSM?` | Reads the security mode |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTBSM:<security_mode>` | Successful read response for AT+UBTBSM? |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| security\_mode | enumerator | Valid values:<br>0: Security not required. No encryption enforced.<br>1: Require at least unauthenticated bonding.<br>2: Require authenticated bonding. No secure connections.<br>3: Require authenticated bonding. Support secure connections. Fallback to simple pairing if the remote side does not support secure connections.<br>4: Require authenticated bonding. Strictly uses secure connections.<br><br>Default value: 0 |

<a name="atubtpm" id="atubtpm"></a>
### **5.1.37 AT+UBTPM - Bluetooth Pairing Mode**

Enable or disable pairing.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTPM=<pairing_mode>` | Writes the pairing mode.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTPM?` | Read current pairing mode. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTPM:<pairing_mode>` | Successful read response for AT+UBTPM? |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| pairing\_mode | enumerator | Valid values:<br>0: Disable pairing mode.<br>1: Enable pairing mode.<br><br>Default value: 0 |

<a name="atubtuc" id="atubtuc"></a>
### **5.1.38 AT+UBTUC - Bluetooth User Confirmation**

The user confirmation is used together with IO capability DisplayYesNo to respond to a user confirmation request ([+UEBTUC](#uebtuc)). The command shall be used only after [+UEBTUC](#uebtuc) has been received.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTUC=<bd_addr>,<confirm>` | Respond to +UEUBTUC and confirm/deny bonding. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| confirm | enumerator | Valid values:<br>0: Deny bonding.<br>1: Confirm bonding. |

<a name="atubtupe" id="atubtupe"></a>
### **5.1.39 AT+UBTUPE - User passkey entry**

The user passkey entry is used together with IO capability KeyboardOnly to respond on a user passkey entry request ([+UEBTUPE](#uebtupe)). This command shall be used only after [+UEBTUPE](#uebtupe) has been received.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTUPE=<bd_addr>,<confirm>[,<passkey>]` | Respond to +UEBTUPE event and confirm/deny bonding. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| confirm | enumerator | Valid values:<br>0: Deny bonding.<br>1: Confirm bonding. |
| passkey | integer | Passkey used to confirm bonding, if confirm is set to no, this can be omitted.<br><br>Valid values: 0..999999 |

<a name="atubtb" id="atubtb"></a>
### **5.1.40 AT+UBTB - Bluetooth Bond**

Performs a GAP bond procedure with another Bluetooth device. For some I/O Capabilities, user interaction is required during the bonding procedure. The procedure to use is determined by the I/O Capabilities and security mode. The maximum number of stored bonds is 30 for NORA-W56X.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTB=<bd_addr>` | Initiate bonding. To perform the bonding, the remote device must be in a pairable and connectable mode. Bond Event [+UEBTB](#uebtb) is generated once the bond is complete. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |

<a name="atubtub" id="atubtub"></a>
### **5.1.41 AT+UBTUB - Bluetooth Unbond**

Unbond from a previously bonded device.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTUB=<bd_addr>` | Removes a single previously bonded device. |
| `AT+UBTUB` | Removes all previously bonded devices. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |


**Notes**<br>
These AT commands will remove the bond from the local device only.

<a name="atubtbdl" id="atubtbdl"></a>
### **5.1.42 AT+UBTBDL - Bluetooth Bonded Devices List**

Reads the list of bonded devices.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTBDL` | Read list of bonded devices. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTBDL:<bd_addr>` | This response is sent for every found device. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |

<a name="atubtdis" id="atubtdis"></a>
### **5.1.43 AT+UBTDIS - Bluetooth Device Information Service**

Write and read the module's Device Information Service (DIS) characteristics.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTDIS=<char_id>,<char_value>` | Set a characteristic value.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UBTDIS=<char_id>` | Read a characteristic value. |
| `AT+UBTDIS?` | Read all individual characteristic of the Device Information Service characteristics. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTDIS:<char_id>,<char_value>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| char\_id | enumerator | Valid values:<br>0: Manufacturer name string. Maximum length of the custom string is 31 characters.<br>1: Model name string. Maximum length of the custom string is 20 characters.<br>2: Firmware revision string. Maximum length of the custom string is 20 characters.<br>3: Software revision string. Maximum length of the custom string is 20 characters. |
| char\_value | string | Value of Device Information Service characteristic. |

<a name="atubtphyr" id="atubtphyr"></a>
### **5.1.44 AT+UBTPHYR - Bluetooth PHY Request**

Request a new PHY configuration for a connection. If tx PHY or rx PHY is 0, the module will select PHYs
based on the peer requirements on that specific direction. If the peer does not support the PHY update procedure,
then the resulting [+UEBTPHYU](#uebtphyu) event will have a error status other than success.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTPHYR=<conn_handle>,<tx_phy>,<rx_phy>` | Requests a Bluetooth Low Energy PHY update. |
| `AT+UBTPHYR=<conn_handle>` | Reads current PHYs for a connection. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTPHYR:<conn_handle>,<tx_phy>,<rx_phy>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of the Bluetooth low energy connection. |
| tx\_phy | integer | Requested PHY for Transmitter:<br>0: Let other side decide<br>OR a bit field with bits:<br>Bit 0: 1 Mbps preferred<br>Bit 1: 2 Mbps preferred<br>Bit 2: Coded PHY<br>Bit 3: Coded PHY type. 0: Use S8 coding, 1: Use S2 coding<br><br>Valid values: 0..15 |
| rx\_phy | integer | Requested PHY for Receiver<br>0: Let other side decide<br>OR a bit field with bits:<br>Bit 0: 1 Mbps preferred<br>Bit 1: 2 Mbps preferred<br>Bit 2: Coded PHY<br><br>Valid values: 0..7 |

<a name="atubtmop" id="atubtmop"></a>
### **5.1.45 AT+UBTMOP - Bluetooth Max Output Power**

Set or read the Bluetooth Max Output Power for all operations including advertising, scanning, and connections.
The output power is specified in dBm.
The valid range is from -20 dBm to +20 dBm but the actual supported range may vary between different products.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTMOP=<int_dBm>` | Set the Bluetooth Max Output Power level.<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |
| `AT+UBTMOP?` | Read current Bluetooth Max Output Power level. Will return error if the Bluetooth Max Output Power has not been set<br>and the default power level is used.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTMOP:<int_dBm>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| int\_dBm | integer | TX power level in dBm, integer part.<br><br>Valid values: -20..20 |

<a name="atubtmopc" id="atubtmopc"></a>
### **5.1.46 AT+UBTMOPC - Bluetooth Max Output Power Clear**

Clear any previously set Bluetooth Max Output Power level, and revert to the default Max Output Power level.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTMOPC` | Clear any previously set max Bluetooth Max Output Power level.<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |

<a name="u_52-unsolicited-response-codes" id="u_52-unsolicited-response-codes"></a>
## **5.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UEBTC](#uebtc) | Event Bluetooth Connected |
| [+UEBTDC](#uebtdc) | Event Bluetooth Disconnected |
| [+UEBTB](#uebtb) | Event Bluetooth Bond status |
| [+UEBTUC](#uebtuc) | Event Bluetooth User Confirmation |
| [+UEBTUPD](#uebtupd) | Event Bluetooth Passkey entry |
| [+UEBTUPE](#uebtupe) | Event Bluetooth Passkey request |
| [+UEBTPHYU](#uebtphyu) | Event Bluetooth PHY update |
| [+UEBTBGD](#uebtbgd) | Event Bluetooth Background Discovery |

<a name="uebtc" id="uebtc"></a>
### **5.2.1 +UEBTC - Event Bluetooth Connected**

Event indicating successful Bluetooth connection.


**Syntax**<br>
```+UEBTC:<conn_handle>,<bd_addr>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of the Bluetooth low energy connection. |
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |

<a name="uebtdc" id="uebtdc"></a>
### **5.2.2 +UEBTDC - Event Bluetooth Disconnected**

Event indicating a disconnected Bluetooth connection.


**Syntax**<br>
```+UEBTDC:<conn_handle>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of the Bluetooth low energy connection. |

<a name="uebtb" id="uebtb"></a>
### **5.2.3 +UEBTB - Event Bluetooth Bond status**

Event indicates that a bonding procedure is completed.


**Syntax**<br>
```+UEBTB:<bd_addr>,<bond_status>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| bond\_status | enumerator | Bonding status<br><br>Valid values:<br>0: Bonding procedure succeeded.<br>1: Bonding procedure failed due to page timeout.<br>2: Bonding failed because of authentication or pairing failed. This could be due to incorrect PIN/passkey.<br>3: Bonding failed because the protection against Man-In-The-Middle attack could not be guaranteed; the generated link key was too weak.<br>4: Bonding failed because peer have lost the bonding info. Use [AT+UBTUB](#atubtub) to delete the local bond to allow re-bonding. |

<a name="uebtuc" id="uebtuc"></a>
### **5.2.4 +UEBTUC - Event Bluetooth User Confirmation**

This event is used while bonding with IO capability DisplayYesNo. This event indicates that the user confirmation of a numeric value is required.


**Syntax**<br>
```+UEBTUC:<bd_addr>,<numeric_value>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| numeric\_value | integer | Numeric value.<br><br>Valid values: 0..999999 |

<a name="uebtupd" id="uebtupd"></a>
### **5.2.5 +UEBTUPD - Event Bluetooth Passkey entry**

This event is used to indicate to the user that a passkey has to be entered on the remote device during a bonding procedure with the IO capability DisplayOnly.


**Syntax**<br>
```+UEBTUPD:<bd_addr>,<numeric_value>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| numeric\_value | integer | Numeric value.<br><br>Valid values: 0..999999 |

<a name="uebtupe" id="uebtupe"></a>
### **5.2.6 +UEBTUPE - Event Bluetooth Passkey request**

This event is used during bonding with IO capability KeyboardOnly to indicate that a passkey is required from the user. User should respond to this event with the [AT+UBTUPE](#atubtupe) command.


**Syntax**<br>
```+UEBTUPE:<bd_addr>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |

<a name="uebtphyu" id="uebtphyu"></a>
### **5.2.7 +UEBTPHYU - Event Bluetooth PHY update**

This event informs the result of a PHY update procedure. It may be generated as a result of the command [AT+UBTPHYR](#atubtphyr), as a successful event if the operation has been initiated by the remote peer, or by a PHY update that the module starts when a connection is set up. The module then requests the preferred PHYs (AT+UBTCS4 and AT+UBTCS5, see [AT+UBTCS](#atubtcs)) if set, or 2M when it is the central of a connection on 1M. A failed automatic 2M request does not generate the event.


**Syntax**<br>
```+UEBTPHYU:<conn_handle>,<phy_status>,<tx_phy>,<rx_phy>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of the Bluetooth low energy connection. |
| phy\_status | integer | Bluetooth status codes:<br>0: Success<br>0x01-0xFF: Error, see Bluetooth Core Specifications, Vol 2, Part D.<br><br><br>Valid values: 0..255 |
| tx\_phy | integer | Requested PHY for Transmitter:<br>0: Let other side decide<br>OR a bit field with bits:<br>Bit 0: 1 Mbps preferred<br>Bit 1: 2 Mbps preferred<br>Bit 2: Coded PHY<br>Bit 3: Coded PHY type. 0: Use S8 coding, 1: Use S2 coding<br><br>Valid values: 0..15 |
| rx\_phy | integer | Requested PHY for Receiver<br>0: Let other side decide<br>OR a bit field with bits:<br>Bit 0: 1 Mbps preferred<br>Bit 1: 2 Mbps preferred<br>Bit 2: Coded PHY<br><br>Valid values: 0..7 |

<a name="uebtbgd" id="uebtbgd"></a>
### **5.2.8 +UEBTBGD - Event Bluetooth Background Discovery**

This event is generated during background discovery when a device is found. The format matches [AT+UBTD](#atubtd) responses.


**Syntax**<br>
```+UEBTBGD:<bd_addr>,<rssi>,<device_name>,<data_type>,<data>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bd\_addr | bd\_addr | Bluetooth device address of the remote device. |
| rssi | integer | Received signal strength in dBm. |
| device\_name | string | Name of the discovered device. |
| data\_type | enumerator | Type of advertising data received.<br><br>Valid values:<br>0: Scan response data.<br>1: Advertise data.<br>2: Extended advertise data. |
| data | byte\_array | Complete advertise/scan response data received from the remote device. |

<a name="gatt-client" id="gatt-client"></a>
# **6 GATT client**

GATT Client

<a name="u_61-at-commands" id="u_61-at-commands"></a>
## **6.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UBTGPSD](#atubtgpsd) | GATT Primary Services Discover |
| [AT+UBTGPSDU](#atubtgpsdu) | GATT Primary Services Discover by UUID |
| [AT+UBTGSCD](#atubtgscd) | GATT Service Characteristics Discover |
| [AT+UBTGCDD](#atubtgcdd) | GATT Characteristic Descriptors Discover |
| [AT+UBTGR](#atubtgr) | GATT Read |
| [AT+UBTGRU](#atubtgru) | GATT Read characteristic by UUID |
| [AT+UBTGW](#atubtgw) | GATT Write |
| [AT+UBTGCCW](#atubtgccw) | GATT Client Configuration Write |
| [AT+UBTGWNR](#atubtgwnr) | GATT Write with No Response |
| [AT+UBTGWL](#atubtgwl) | GATT Write long |

<a name="atubtgpsd" id="atubtgpsd"></a>
### **6.1.1 AT+UBTGPSD - GATT Primary Services Discover**

List all GATT services on the GATT server.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGPSD=<conn_handle>` | Discover all primary services on the remote device. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGPSD:<conn_handle>,<start_handle>,<end_handle>,<uuid>` | This response is sent for each service found. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| start\_handle | integer | Service start handle. |
| end\_handle | integer | Service end handle. |
| uuid | byte\_array | UUID of attribute. Either 16-bit or 128-bit. |

<a name="atubtgpsdu" id="atubtgpsdu"></a>
### **6.1.2 AT+UBTGPSDU - GATT Primary Services Discover by UUID**

Discovers all primary services by UUID on the remote device.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGPSDU=<conn_handle>,<uuid>` | Start discovery. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGPSDU:<conn_handle>,<start_handle>,<end_handle>` | This response is sent for each service found. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| uuid | byte\_array | UUID of attribute. Either 16-bit or 128-bit. |
| start\_handle | integer | Service start handle. |
| end\_handle | integer | Service end handle. |

<a name="atubtgscd" id="atubtgscd"></a>
### **6.1.3 AT+UBTGSCD - GATT Service Characteristics Discover**

This command will list all characteristics belonging to a service on the GATT server.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGSCD=<conn_handle>,<start>,<end>` | Discover all characteristics of a service. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGSCD:<conn_handle>,<attr_handle>,<properties>,<value_handle>,<uuid>` | This response is sent for each characteristic found. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| start | integer | Service start handle. |
| end | integer | Service end handle. |
| attr\_handle | integer | Attribute handle of the characteristic |
| properties | byte\_array | Bit mask describing the properties of the characteristic |
| value\_handle | integer | Attribute handle of the characteristic value. |
| uuid | byte\_array | UUID of attribute. Either 16-bit or 128-bit. |

<a name="atubtgcdd" id="atubtgcdd"></a>
### **6.1.4 AT+UBTGCDD - GATT Characteristic Descriptors Discover**

Discover Characteristics Descriptors. This command will list all descriptors of a characteristic on the GATT server.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGCDD=<conn_handle>,<value_handle>,<char_end_handle>` | Discover all descriptors of a characteristic. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGCDD:<conn_handle>,<char_handle>,<desc_handle>,<uuid>` | This response is sent for each descriptor found. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| value\_handle | integer | Attribute handle of the characteristic value. |
| char\_end\_handle | integer | End handle of characteristic to which descriptor discovery is being performed. |
| char\_handle | integer | Characteristic handle. |
| desc\_handle | integer | Descriptor handle. |
| uuid | byte\_array | UUID of attribute. Either 16-bit or 128-bit. |

<a name="atubtgr" id="atubtgr"></a>
### **6.1.5 AT+UBTGR - GATT Read**

Read a characteristic value.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGR=<conn_handle>,<value_handle>` | Reads the characteristic; all bytes included. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGR:<conn_handle>,<value_handle>,<hex_data>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| value\_handle | integer | Attribute handle of the characteristic value. |
| hex\_data | byte\_array | Characteristic data in hexadecimal form. For example, 070809AABBCC |

<a name="atubtgru" id="atubtgru"></a>
### **6.1.6 AT+UBTGRU - GATT Read characteristic by UUID**

Read GATT characteristic values by UUID.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGRU=<conn_handle>,<start>,<end>,<uuid>` | Read all the characteristics by UUID. It will read all the bytes in each characteristic. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGRU:<conn_handle>,<value_handle>,<hex_data>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| start | integer | Start handle. |
| end | integer | End handle. |
| uuid | byte\_array | UUID of attribute. Either 16-bit or 128-bit. |
| value\_handle | integer | Attribute handle of the characteristic value. |
| hex\_data | byte\_array | Characteristic data in hexadecimal form. For example, 070809AABBCC |

<a name="atubtgw" id="atubtgw"></a>
### **6.1.7 AT+UBTGW - GATT Write**

Write a characteristic value.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGW=<conn_handle>,<value_handle>,<hex_data>` | Write the characteristic value. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| value\_handle | integer | Attribute handle of the characteristic value. |
| hex\_data | byte\_array | Characteristic data in hexadecimal form. For example, 070809AABBCC |

<a name="atubtgccw" id="atubtgccw"></a>
### **6.1.8 AT+UBTGCCW - GATT Client Configuration Write**

Write characteristic configuration to enable notifications or indications.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGCCW=<conn_handle>,<desc_handle>,<config>` | Writes the client characteristic configuration. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| desc\_handle | integer | Descriptor handle. |
| config | enumerator | Valid values:<br>0: None<br>1: Enable notifications<br>2: Enable indications<br>3: Enable notifications and indications |

<a name="atubtgwnr" id="atubtgwnr"></a>
### **6.1.9 AT+UBTGWNR - GATT Write with No Response**

Write the characteristic with no response message from the remote side.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGWNR=<conn_handle>,<value_handle>,<hex_data>` | Write characteristic. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| value\_handle | integer | Attribute handle of the characteristic value. |
| hex\_data | byte\_array | Characteristic data in hexadecimal form. For example, 070809AABBCC |

<a name="atubtgwl" id="atubtgwl"></a>
### **6.1.10 AT+UBTGWL - GATT Write long**

Write a long characteristic.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGWL=<conn_handle>,<value_handle>,<hex_data>,<reliable>,<flag>,<offset>` | Write long characteristic. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| value\_handle | integer | Attribute handle of the characteristic value. |
| hex\_data | byte\_array | Characteristic data in hexadecimal form. For example, 070809AABBCC |
| reliable | enumerator | Valid values:<br>0: Not reliable<br>1: Reliable |
| flag | enumerator | Valid values:<br>0: Final data<br>1: More data<br>2: Cancel data writing |
| offset | integer |  |

<a name="u_62-unsolicited-response-codes" id="u_62-unsolicited-response-codes"></a>
## **6.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UEBTGCN](#uebtgcn) | Event GATT Client Notification |
| [+UEBTGCI](#uebtgci) | Event GATT Client Indication |

<a name="uebtgcn" id="uebtgcn"></a>
### **6.2.1 +UEBTGCN - Event GATT Client Notification**

GATT Client Notification. This event is received when the remote side sends a notification.


**Syntax**<br>
```+UEBTGCN:<conn_handle>,<value_handle>,<hex_data>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| value\_handle | integer | Attribute handle of the characteristic value. |
| hex\_data | byte\_array | Characteristic data in hexadecimal form. For example, 070809AABBCC |

<a name="uebtgci" id="uebtgci"></a>
### **6.2.2 +UEBTGCI - Event GATT Client Indication**

GATT Client Indication. This event is received when the remote side sends an indication.


**Syntax**<br>
```+UEBTGCI:<conn_handle>,<value_handle>,<hex_data>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Bluetooth Low Energy connection handle. |
| value\_handle | integer | Attribute handle of the characteristic value. |
| hex\_data | byte\_array | Characteristic data in hexadecimal form. For example, 070809AABBCC |

<a name="gatt-server" id="gatt-server"></a>
# **7 GATT Server**

GATT Server

<a name="u_71-at-commands" id="u_71-at-commands"></a>
## **7.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UBTGS](#atubtgs) | GATT Service define |
| [AT+UBTGC](#atubtgc) | GATT Characteristic define |
| [AT+UBTGHCC](#atubtghcc) | GATT Host Controlled Characteristic |
| [AT+UBTGD](#atubtgd) | GATT Descriptor define |
| [AT+UBTGSA](#atubtgsa) | GATT Service Activate |
| [AT+UBTGRRR](#atubtgrrr) | GATT Read Request Respond |
| [AT+UBTGNS](#atubtgns) | GATT Notification Send |
| [AT+UBTGIS](#atubtgis) | GATT Indication Send |
| [AT+UBTGAV](#atubtgav) | GATT Attribute Value |
| [AT+UBTGRRRE](#atubtgrrre) | GATT Read Request Respond with error code |
| [AT+UBTGWRE](#atubtgwre) | GATT Write Respond with Error code |
| [AT+UBTGWRR](#atubtgwrr) | GATT Write Request Respond |
| [AT+UBTGSCI](#atubtgsci) | GATT Service Changed Indication |

<a name="atubtgs" id="atubtgs"></a>
### **7.1.1 AT+UBTGS - GATT Service define**

Command to define a GATT service according to a 16-bit Service Assigned Number from Bluetooth SIG or a 128-bit user defined service number.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGS=<uuid>` | Defines a service. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGS:<ser_handle>` | Successful write response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| uuid | byte\_array | UUID of service. This can be either 16 bit or 128 bit. |
| ser\_handle | integer | Handle of the created service. |

<a name="atubtgc" id="atubtgc"></a>
### **7.1.2 AT+UBTGC - GATT Characteristic define**

Command to add a GATT characteristic to the most recent GATT service record created with [AT+UBTGS](#atubtgs).


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGC=<uuid>,<properties>,<read_security>,<write_security>,<value>[,<max_length>]` | Create a new characteristic in the GATT table for a GATT server. The CCCD for the characteristic, if applicable, is created here. Extended properties such as CPFD, CUDD, and SCCD are not supported. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGC:<value_handle>,<cccd_handle>` | Successful write response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| uuid | byte\_array | UUID of characteristic. This can be either 16 bit or 128 bit. |
| properties | byte\_array | Property value (a bit field):<br>Broadcast: 0x01 - If set, it allows broadcasts of the Characteristic Value using Characteristic Configuration Descriptor.<br>Read: 0x02 - If set, it allows reads of the Characteristic Value.<br>Write Without Response: 0x04 - If set, it allows writing of the Characteristic Value without response.<br>Write: 0x08 - If set, it allows writing of the Characteristic Value with response.<br>Notify: 0x10 - If set, it allows notifications of a characteristic value.<br>Indicate: 0x20 - If set, it allows indication of a characteristic value with acknowledgement.<br>Authenticated Signed Writes: 0x40 - If set, it allows signed writes to the characteristic value.<br>Reserved Bit: 0x80 - Do not use. Reserved for future use.<br><br><br>Valid length: 1 only |
| read\_security | enumerator | Valid values:<br>1: No encryption required.<br>2: Unauthenticated encryption required.<br>3: Authenticated encryption required. |
| write\_security | enumerator | Valid values:<br>1: No encryption required.<br>2: Unauthenticated encryption required.<br>3: Authenticated encryption required. |
| value | byte\_array | Default characteristic value before any value is pushed to it. A characteristic value can be 244 bytes long. |
| max\_length | integer | Maximum length of the characteristic in bytes. The maximum value is 244 bytes.<br><br>Valid values: 1..244 |
| value\_handle | integer | Added characteristic handle. |
| cccd\_handle | integer | CCCD characteristic handle. This value is zero if there is no CCCD. |

<a name="atubtghcc" id="atubtghcc"></a>
### **7.1.3 AT+UBTGHCC - GATT Host Controlled Characteristic**

Create a new host controlled characteristic in the GATT table for a GATT server. The CCCD for the characteristic, if applicable, is created here. Extended properties such as CPFD, CUDD, and SCCD are not supported.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGHCC=<uuid>,<properties>,<read_security>,<write_security>` | Define a characteristic. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGHCC:<value_handle>,<cccd_handle>` | Successful write response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| uuid | byte\_array | UUID of characteristic. This can be either 16 bit or 128 bit. |
| properties | byte\_array | Property value (a bit field):<br>Broadcast: 0x01 - If set, it allows broadcasts of the Characteristic Value using Characteristic Configuration Descriptor.<br>Read: 0x02 - If set, it allows reads of the Characteristic Value.<br>Write Without Response: 0x04 - If set, it allows writing of the Characteristic Value without response.<br>Write: 0x08 - If set, it allows writing of the Characteristic Value with response.<br>Notify: 0x10 - If set, it allows notifications of a characteristic value.<br>Indicate: 0x20 - If set, it allows indication of a characteristic value with acknowledgement.<br>Authenticated Signed Writes: 0x40 - If set, it allows signed writes to the characteristic value.<br>Reserved Bit: 0x80 - Do not use. Reserved for future use.<br><br><br>Valid length: 1 only |
| read\_security | enumerator | Valid values:<br>1: No encryption required.<br>2: Unauthenticated encryption required.<br>3: Authenticated encryption required. |
| write\_security | enumerator | Valid values:<br>1: No encryption required.<br>2: Unauthenticated encryption required.<br>3: Authenticated encryption required. |
| value\_handle | integer | Value handle of the added characteristic. |
| cccd\_handle | integer | Client Characteristic Configuration Descriptor (CCCD) handle of the added characteristic. This value is zero if there is no CCCD. |

<a name="atubtgd" id="atubtgd"></a>
### **7.1.4 AT+UBTGD - GATT Descriptor define**

Define a vendor defined descriptor. Standard Bluetooth low energy descriptors such as CCCD are created while creating the characteristic in [AT+UBTGC](#atubtgc) command.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGD=<uuid>,<read_security>,<write_security>,<value>[,<max_length>]` | Define descriptor. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UBTGD:<desc_handle>` | Successful write response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| uuid | byte\_array | UUID of characteristic. This can be either 16 bit or 128 bit. |
| read\_security | enumerator | Valid values:<br>1: No encryption required.<br>2: Unauthenticated encryption required.<br>3: Authenticated encryption required. |
| write\_security | enumerator | Valid values:<br>1: No encryption required.<br>2: Unauthenticated encryption required.<br>3: Authenticated encryption required. |
| value | byte\_array | Descriptor value. This can be 23 bytes long. |
| max\_length | integer | Maximum length of the descriptor in bytes. The maximum value is 23 bytes.<br><br>Valid values: 1..23 |
| desc\_handle | integer | Handle of the created descriptor. |

<a name="atubtgsa" id="atubtgsa"></a>
### **7.1.5 AT+UBTGSA - GATT Service Activate**

Activate the service defined with the [AT+UBTGS](#atubtgs) command. After this command is issued, it is not possible to add more characteristics or descriptors to the service.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGSA` | Activate current defined service. |

<a name="atubtgrrr" id="atubtgrrr"></a>
### **7.1.6 AT+UBTGRRR - GATT Read Request Respond**

Respond to an unsolicited request to read (see [+UEBTGRR](#uebtgrr)) from a remote GATT client.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGRRR=<conn_handle>,<value>` | Responds to read request. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | GAP handle of the connected device. |
| value | byte\_array | Characteristic value. This can be 244 bytes long. |

<a name="atubtgns" id="atubtgns"></a>
### **7.1.7 AT+UBTGNS - GATT Notification Send**

Send notifications to a remote client. This also updates the value of the characteristic.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGNS=<conn_handle>,<char_handle>,<value>` | Send notification |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | GAP handle of the connected device. |
| char\_handle | integer | Characteristic value handle. |
| value | byte\_array | Characteristic value. The maximum length is the current MTU size - 3. |

<a name="atubtgis" id="atubtgis"></a>
### **7.1.8 AT+UBTGIS - GATT Indication Send**

Send indication to a remote client. This also updates the value of the characteristic.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGIS=<conn_handle>,<char_handle>,<value>` | Send notification |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | GAP handle of the connected device. |
| char\_handle | integer | Characteristic value handle. |
| value | byte\_array | Characteristic value. The maximum length is the current MTU size - 3. |

<a name="atubtgav" id="atubtgav"></a>
### **7.1.9 AT+UBTGAV - GATT Attribute Value**

Update the value of an attribute. In case of characteristics which allow indications and notifications, this command will update the value without sending any indications or notifications to the remote side.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGAV=<attr_handle>,<value>` | Set attribute value. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| attr\_handle | integer | Attribute handle. |
| value | byte\_array | Characteristic value. This can be 244 bytes long. |

<a name="atubtgrrre" id="atubtgrrre"></a>
### **7.1.10 AT+UBTGRRRE - GATT Read Request Respond with error code**

Respond to read request with application error code.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGRRRE=<conn_handle>,<error_code>` | Respond with error code. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | GAP handle of connected device. |
| error\_code | byte\_array | Application error code. Allowed value range: 0x80-0x9F<br><br>Valid length: 1 only |

<a name="atubtgwre" id="atubtgwre"></a>
### **7.1.11 AT+UBTGWRE - GATT Write Respond with Error code**

Respond to write operation with application error code.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGWRE=<conn_handle>,<error_code>` | Respond with error code. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | GAP handle of connected device. |
| error\_code | byte\_array | Application error code. Allowed value range: 0x80-0x9F<br><br>Valid length: 1 only |

<a name="atubtgwrr" id="atubtgwrr"></a>
### **7.1.12 AT+UBTGWRR - GATT Write Request Respond**

Accept write request from GATT client.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGWRR=<conn_handle>` | Respond to write request. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | GAP handle of connected device. |

<a name="atubtgsci" id="atubtgsci"></a>
### **7.1.13 AT+UBTGSCI - GATT Service Changed Indication**

Sends an indication to the remote peer client that the attribute table of the local GATT server has changed.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UBTGSCI=<conn_handle>,<start_handle>,<end_handle>` | Send Service Changed Indication. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | GAP handle of connected device. |
| start\_handle | integer | Start of the affected attribute handle range. |
| end\_handle | integer | End of the affected attribute handle range. |

<a name="u_72-unsolicited-response-codes" id="u_72-unsolicited-response-codes"></a>
## **7.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UEBTGCW](#uebtgcw) | Event GATT Server Write |
| [+UEBTGRR](#uebtgrr) | Event GATT Server Read Response |
| [+UEBTGIC](#uebtgic) | Event GATT Server Indication Confirmation |

<a name="uebtgcw" id="uebtgcw"></a>
### **7.2.1 +UEBTGCW - Event GATT Server Write**

Unsolicited response code for GATT Server. This event occurs when a remote client writes to an attribute.


**Syntax**<br>
```+UEBTGCW:<conn_handle>,<value_handle>,<value>,<options>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | GAP connection handle. |
| value\_handle | integer | Characteristic value handle. |
| value | byte\_array | The data as hex string. For example, 070809AABBCC |
| options | enumerator | Valid values:<br>0: Write without Response performed<br>1: Write with Response performed<br>2: Write long performed |

<a name="uebtgrr" id="uebtgrr"></a>
### **7.2.2 +UEBTGRR - Event GATT Server Read Response**

Unsolicited response code for GATT Server. This event occurs when a remote client reads an attribute over the air. The event should be responded with [AT+UBTGRRR](#atubtgrrr).


**Syntax**<br>
```+UEBTGRR:<conn_handle>,<value_handle>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Handle of the connected device. |
| value\_handle | integer | Handle of the characteristic value. |

<a name="uebtgic" id="uebtgic"></a>
### **7.2.3 +UEBTGIC - Event GATT Server Indication Confirmation**

Unsolicited response code for GATT Server. This event occurs when a remote GATT client acknowledges the receipt of an indication message sent using [AT+UBTGIS](#atubtgis).


**Syntax**<br>
```+UEBTGIC:<conn_handle>,<char_handle>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connected device handle. |
| char\_handle | integer | Characteristic value handle. |

<a name="wi-fi" id="wi-fi"></a>
# **8 Wi-Fi**

Wi-Fi Commands

NORA-W56X supports up to 4 connected stations in access point mode.


<a name="u_81-at-commands" id="u_81-at-commands"></a>
## **8.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UWHN](#atuwhn) | Wi-Fi Host Name |
| [AT+UWSSE](#atuwsse) | Wi-Fi Station Enterprise security |
| [AT+UWSS](#atuwss) | Wi-Fi Security Config |
| [AT+UWSSP](#atuwssp) | Wi-Fi Station PEAP security |
| [AT+UWSSET](#atuwsset) | Wi-Fi Station Security Enterprise Tunneled |
| [AT+UWSSW](#atuwssw) | Wi-Fi Station Security WPA |
| [AT+UWSSO](#atuwsso) | Wi-Fi Station Security Open |
| [AT+UWSCP](#atuwscp) | Wi-Fi Station Connection Parameters |
| [AT+UWSIPS](#atuwsips) | Wi-Fi Station IP Static configuration |
| [AT+UWSIPD](#atuwsipd) | Wi-Fi Station IP with DHCP |
| [AT+UWSIP](#atuwsip) | Wi-Fi Station IP configuration |
| [AT+UWAPIPS](#atuwapips) | Wi-Fi Access Point IP Static configuration |
| [AT+UWAPIP](#atuwapip) | Wi-Fi Access Point IP configuration |
| [AT+UWSC](#atuwsc) | Wi-Fi Station Connect |
| [AT+UWSDC](#atuwsdc) | Wi-Fi Station Disconnect |
| [AT+UWSNST](#atuwsnst) | Wi-Fi Station Network Status |
| [AT+UWRD](#atuwrd) | Wi-Fi Regulatory Domain |
| [AT+UWCL](#atuwcl) | Wi-Fi Channel List |
| [AT+UWCLR](#atuwclr) | Wi-Fi Channel List Reset |
| [AT+UWAC](#atuwac) | Wi-Fi Active Channels |
| [AT+UWMOP](#atuwmop) | Set Max Wi-Fi Output Power |
| [AT+UWMOPC](#atuwmopc) | Wi-Fi Max Output Power Clear |
| [AT+UWSSC](#atuwssc) | Wi-Fi Station Scan |
| [AT+UWSST](#atuwsst) | Wi-Fi Station Status |
| [AT+UWAPA](#atuwapa) | Wi-Fi Access Point Activate |
| [AT+UWAPD](#atuwapd) | Wi-Fi Access Point Deactivate |
| [AT+UWAPCP](#atuwapcp) | Wi-Fi AP Connection Parameters |
| [AT+UWAPSW](#atuwapsw) | Wi-Fi AP Security WPA |
| [AT+UWAPSO](#atuwapso) | Wi-Fi AP Security Open |
| [AT+UWAPS](#atuwaps) | Wi-Fi AP Security |
| [AT+UWAPCS](#atuwapcs) | Wi-Fi Access Point Connected Stations |
| [AT+UWAPNST](#atuwapnst) | Wi-Fi Access Point Network Status |
| [AT+UWSROE](#atuwsroe) | Wi-Fi Station Roaming Enable/Disable |
| [AT+UWSROS](#atuwsros) | Wi-Fi Station Roaming Settings |

<a name="atuwhn" id="atuwhn"></a>
### **8.1.1 AT+UWHN - Wi-Fi Host Name**

Set hostname for Wi-Fi interfaces. Note that AP and Station will both use the stored hostname


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWHN=<host_name>` | Set the Host Name<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWHN?` | Reads the current hostname |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWHN:<host_name>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| host\_name | string | Valid length: 0..40<br><br>Default value: NORA-W36-xxxxxxxxxxxx where xxxxxxxxxxxx is the Wi-Fi station mac address<br>If the hostname is set to "" it will be restored to the factory value after reset<br> |

<a name="atuwsse" id="atuwsse"></a>
### **8.1.2 AT+UWSSE - Wi-Fi Station Enterprise security**

Configure enterprise security. Certificates must be uploaded to the module before being used in this command, see [AT+USECUB](#atusecub)


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSSE=<wlan_handle>,<ca_name>,<client_cert_name>,<client_key_name>[,<identity>]` | Set the EAP-TLS connection parameters to use. (DEPRECATED - Use the version with tls_version parameter instead)<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSSE=<wlan_handle>,<tls_version>,<ca_name>,<client_cert_name>,<client_key_name>[,<identity>]` | Set the EAP-TLS connection parameters to use.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| ca\_name | string | Name of the certificate authority (CA) certificate to use<br><br>Valid length: 1..32 |
| client\_cert\_name | string | Name of the client certificate to use<br><br>Valid length: 1..32 |
| client\_key\_name | string | Name of the private key for client certificate<br><br>Valid length: 1..32 |
| identity | string | Identity for EAP-TLS<br><br>Valid length: 1..31 |
| tls\_version | enumerator | TLS version to use<br><br>Valid values:<br>0: Disable TLS<br>1: TLS 1.2<br>2: TLS 1.3<br>3: TLS 1.2 or 1.3 (negotiate highest) |

<a name="atuwss" id="atuwss"></a>
### **8.1.3 AT+UWSS - Wi-Fi Security Config**

Read the current security parameter configuration, for Wi-Fi station


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSS=<wlan_handle>` | Get the current Wi-Fi station security config |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWSS:<wlan_handle>,<security_mode>,<wpa_threshold>` | Response if security mode is WPA |
| `+UWSS:<wlan_handle>,<security_mode>` | Response if security mode is Open |
| `+UWSS:<wlan_handle>,<security_mode>,<ca_name>,<client_cert_name>,<client_key_name>,<identity>` | Response if security mode is EAP-TLS. Emitted when security was configured<br>using AT+UWSSE without <tls_version> (DEPRECATED). Prefer configuring with<br><tls_version> so that the +UWSS variant including <tls_version> is emitted instead<br> |
| `+UWSS:<wlan_handle>,<security_mode>,<tls_version>,<ca_name>,<client_cert_name>,<client_key_name>,<identity>` | Response if security mode is EAP-TLS<br> |
| `+UWSS:<wlan_handle>,<security_mode>,<username>,<ca_name>` | Response if security mode is PEAP. Emitted when security was configured<br>using AT+UWSSP without <tls_version> (DEPRECATED). Prefer configuring with<br><tls_version> so that the +UWSS variant including <tls_version> is emitted instead<br> |
| `+UWSS:<wlan_handle>,<security_mode>,<tls_version>,<username>,<ca_name>` | Response if security mode is PEAP<br> |
| `+UWSS:<wlan_handle>,<security_mode>,<tls_version>,<ttls_inner_auth>,<username>,<ca_name>,<server_name>,<anonymous_identity>` | EAP-TTLS configuration. The password is never returned. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| security\_mode | enumerator | The current security mode.<br><br>Valid values:<br>0: Open security<br>1: WPA security<br>2: EAP-TLS security<br>3: PEAP security<br>4: EAP-TTLS security |
| wpa\_threshold | enumerator | Lowest WPA version to connect to<br><br>Valid values:<br>0: Only connect to access points that support WPA2 or up<br>1: Only connect to access points that support WPA3<br><br>Default value: 0 |
| ca\_name | string | Name of the certificate authority (CA) certificate to use<br><br>Valid length: 1..32 |
| client\_cert\_name | string | Name of the client certificate to use<br><br>Valid length: 1..32 |
| client\_key\_name | string | Name of the private key for client certificate<br><br>Valid length: 1..32 |
| identity | string | Identity for EAP-TLS<br><br>Valid length: 1..31 |
| tls\_version | enumerator | TLS version to use<br><br>Valid values:<br>0: Disable TLS<br>1: TLS 1.2<br>2: TLS 1.3<br>3: TLS 1.2 or 1.3 (negotiate highest) |
| username | string | User name for PEAP authentication.<br><br>Valid length: 1..31 |
| ttls\_inner\_auth | enumerator | Inner authentication method for EAP-TTLS. No automatic fallback is performed.<br><br>Valid values:<br>0: MSCHAPv2<br>1: PAP |
| server\_name | string | Expected DNS name in the RADIUS server certificate, empty if name matching is disabled<br><br>Valid length: 0..253 |
| anonymous\_identity | string | Anonymous outer identity, empty when not configured<br><br>Valid length: 0..31 |

<a name="atuwssp" id="atuwssp"></a>
### **8.1.4 AT+UWSSP - Wi-Fi Station PEAP security**

Configure PEAP security. CA certificate must be uploaded first if used here, see [AT+USECUB](#atusecub)


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSSP=<wlan_handle>,<peap_user>,<peap_password>[,<ca_name>]` | Set the PEAP connection parameters to use. (DEPRECATED - Use the version with tls_version parameter instead)<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSSP=<wlan_handle>,<tls_version>,<peap_user>,<peap_password>[,<ca_name>]` | Set the PEAP connection parameters to use.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| peap\_user | string | User name for PEAP authentication. Could be either only username or username@domain. Use @ as separator<br><br><br>Valid length: 1..31 |
| peap\_password | string | Password for PEAP authentication.<br><br>Valid length: 1..31 |
| ca\_name | string | Name of the certificate authority (CA) certificate to use<br><br>Valid length: 1..32 |
| tls\_version | enumerator | TLS version to use<br><br>Valid values:<br>0: Disable TLS<br>1: TLS 1.2<br>2: TLS 1.3<br>3: TLS 1.2 or 1.3 (negotiate highest) |

<a name="atuwsset" id="atuwsset"></a>
### **8.1.5 AT+UWSSET - Wi-Fi Station Security Enterprise Tunneled**

Configure EAP-TTLS with MSCHAPv2 or PAP inner authentication. Upload the trusted
CA using [AT+USECUB](#atusecub) first. Server certificate chain verification is required.
Server name verification is optional. This command does not establish a connection.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSSET=<wlan_handle>,<tls_version>,<ttls_inner_auth>,<username>,<password>,<ca_name>,<server_name>[,<anonymous_identity>]` | Set TTLS parameters atomically while the station configuration is inactive.<br>Only TLS 1.2 is currently supported. No client certificate or key is needed.<br>Omitting anonymous_identity or setting it to an empty string clears it;<br>username is then used as the outer identity. The password is never read back.<br><br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| tls\_version | integer | TLS version. 1 selects TLS 1.2.<br><br>Valid values: 1 only |
| ttls\_inner\_auth | enumerator | Inner authentication method for EAP-TTLS. No automatic fallback is performed.<br><br>Valid values:<br>0: MSCHAPv2<br>1: PAP |
| username | string | Inner authentication username, optionally including a realm.<br><br>Valid length: 1..31 |
| password | string | Inner authentication password.<br><br>Valid length: 1..31 |
| ca\_name | string | Name of the certificate authority (CA) certificate to use<br><br>Valid length: 1..32 |
| server\_name | string | Expected RADIUS server certificate DNS name. Empty disables name matching, but not CA verification.<br><br>Valid length: 0..253 |
| anonymous\_identity | string | Optional outer identity. Empty means use the inner username.<br><br>Valid length: 0..31 |

<a name="atuwssw" id="atuwssw"></a>
### **8.1.6 AT+UWSSW - Wi-Fi Station Security WPA**

Configure WPA security


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSSW=<wlan_handle>,<passphrase>,<wpa_threshold>` | Set WPA connection parameters to use<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| passphrase | string | Passphrase to use for WPA connection<br><br>Valid length: 8..63 |
| wpa\_threshold | enumerator | Lowest WPA version to connect to<br><br>Valid values:<br>0: Only connect to access points that support WPA2 or up<br>1: Only connect to access points that support WPA3<br><br>Default value: 0 |

<a name="atuwsso" id="atuwsso"></a>
### **8.1.7 AT+UWSSO - Wi-Fi Station Security Open**

Configure open security


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSSO=<wlan_handle>` | Sets security to open security<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |

<a name="atuwscp" id="atuwscp"></a>
### **8.1.8 AT+UWSCP - Wi-Fi Station Connection Parameters**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSCP=<wlan_handle>,<ssid>` | Sets the connection parameters for the connection.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSCP=<wlan_handle>` | Reads the connection parameters for the connection. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWSCP:<wlan_handle>,<ssid>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| ssid | string | SSID<br><br>Valid length: 0..32 |

<a name="atuwsips" id="atuwsips"></a>
### **8.1.9 AT+UWSIPS - Wi-Fi Station IP Static configuration**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSIPS=<wlan_handle>,<ip_addr>,<subnet_mask>,<gateway>[,<prim_dns>[,<sec_dns>]]` | Sets ip configuration to use static ip<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| ip\_addr | ip\_addr | Static IPv4 address<br><br>Default value: 0.0.0.0 |
| subnet\_mask | ip\_addr | Subnet mask<br><br>Default value: 0.0.0.0 |
| gateway | ip\_addr | IPv4 gateway address<br><br>Default value: 0.0.0.0 |
| prim\_dns | ip\_addr | IPv4 primary dns address<br><br>Default value: 0.0.0.0 |
| sec\_dns | ip\_addr | IPv4 secondary dns address<br><br>Default value: 0.0.0.0 |

<a name="atuwsipd" id="atuwsipd"></a>
### **8.1.10 AT+UWSIPD - Wi-Fi Station IP with DHCP**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSIPD=<wlan_handle>` | Sets ip configuration to receive ip address via dhcp<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |

<a name="atuwsip" id="atuwsip"></a>
### **8.1.11 AT+UWSIP - Wi-Fi Station IP configuration**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSIP=<wlan_handle>` | Read the current configuration for IP address assignment |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWSIP:<wlan_handle>,<ip_mode>` | Response if IP mode is DHCP |
| `+UWSIP:<wlan_handle>,<ip_mode>,<ip_addr>,<subnet_mask>,<gateway>,<prim_dns>,<sec_dns>` | Response if IP mode is set to be static |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| ip\_mode | enumerator | IP assignment<br><br>Valid values:<br>0: DHCP<br>1: Static IP |
| ip\_addr | ip\_addr | Static IPv4 address<br><br>Default value: 0.0.0.0 |
| subnet\_mask | ip\_addr | Subnet mask<br><br>Default value: 0.0.0.0 |
| gateway | ip\_addr | IPv4 gateway address<br><br>Default value: 0.0.0.0 |
| prim\_dns | ip\_addr | IPv4 primary dns address<br><br>Default value: 0.0.0.0 |
| sec\_dns | ip\_addr | IPv4 secondary dns address<br><br>Default value: 0.0.0.0 |

<a name="atuwapips" id="atuwapips"></a>
### **8.1.12 AT+UWAPIPS - Wi-Fi Access Point IP Static configuration**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPIPS=<ip_addr>,<subnet_mask>,<gateway>[,<prim_dns>[,<sec_dns>]]` | Configure static ip for Access Point mode<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| ip\_addr | ip\_addr | Static IPv4 address<br><br>Default value: 0.0.0.0 |
| subnet\_mask | ip\_addr | Subnet mask<br><br>Default value: 0.0.0.0 |
| gateway | ip\_addr | IPv4 gateway address<br><br>Default value: 0.0.0.0 |
| prim\_dns | ip\_addr | IPv4 primary dns address<br><br>Default value: 0.0.0.0 |
| sec\_dns | ip\_addr | IPv4 secondary dns address<br><br>Default value: 0.0.0.0 |

<a name="atuwapip" id="atuwapip"></a>
### **8.1.13 AT+UWAPIP - Wi-Fi Access Point IP configuration**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPIP?` | Read the current configuration for IP address assignment |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWAPIP:<ip_mode>,<ip_addr>,<subnet_mask>,<gateway>,<prim_dns>,<sec_dns>` | Response if IP mode is set to be static |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| ip\_mode | enumerator | IP assignment<br><br>Valid values:<br>0: DHCP<br>1: Static IP |
| ip\_addr | ip\_addr | Static IPv4 address<br><br>Default value: 0.0.0.0 |
| subnet\_mask | ip\_addr | Subnet mask<br><br>Default value: 0.0.0.0 |
| gateway | ip\_addr | IPv4 gateway address<br><br>Default value: 0.0.0.0 |
| prim\_dns | ip\_addr | IPv4 primary dns address<br><br>Default value: 0.0.0.0 |
| sec\_dns | ip\_addr | IPv4 secondary dns address<br><br>Default value: 0.0.0.0 |

<a name="atuwsc" id="atuwsc"></a>
### **8.1.14 AT+UWSC - Wi-Fi Station Connect**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSC=<wlan_handle>` | Initiate connection to Wi-Fi network<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |

<a name="atuwsdc" id="atuwsdc"></a>
### **8.1.15 AT+UWSDC - Wi-Fi Station Disconnect**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSDC` | Disconnect from Wi-Fi network |

<a name="atuwsnst" id="atuwsnst"></a>
### **8.1.16 AT+UWSNST - Wi-Fi Station Network Status**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSNST=<net_status_id>` | Show current status of Wi-Fi station network interface |
| `AT+UWSNST?` | Show current status of Wi-Fi station network interface |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWSNST:<net_status_id>,<net_status_val>` | Send for every applicable status |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| net\_status\_id | enumerator | Valid values:<br>0: The current IPv4 address.<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>1: The current subnet mask<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>2: The current gateway<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>3: The current primary DNS server<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>4: The current secondary DNS server<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>5: The current IPv6 link local address<br>Note: If network is down this will be [0000:0000:0000:0000:0000:0000:0000:0000] regardless of IP setting<br> |
| net\_status\_val | ip\_addr | IP address |

<a name="atuwrd" id="atuwrd"></a>
### **8.1.17 AT+UWRD - Wi-Fi Regulatory Domain**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWRD=<reg_domain>` | Set the regulatory domain for all Wi-Fi interfaces. This will configure the channel list and power levels for Wi-Fi. Make sure to set the correct code for the region the device will be operating in. Both 2.4 and 5 GHz band is always operative. Set the domain before starting AP or Station<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWRD?` | Read regulatory domain |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWRD:<reg_domain>` | Current regulatory domain |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| reg\_domain | enumerator | Regulatory domain<br><br>Valid values:<br>0: World<br>Supported Channels;<br>1-11<br>36,40,44,48<br>52,56,60,64<br><br>1: ETSI<br>Supported Channels;<br>1-13<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,120,124,128,132,136,140<br>149,153,157,161,165<br><br>2: FCC<br>Supported Channels;<br>1-11<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,120,124,128,132,136,140<br>144<br>149,153,157,161,165<br><br>3: IC/ISED<br>Supported Channels;<br>1-11<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,132,136,140<br>144<br>149,153,157,161,165<br><br>4: NZ<br>Supported Channels;<br>1-13<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,120,124,128,132,136,140<br>149,153,157,161,165<br><br>5: MKK/Japan<br>Supported Channels;<br>1-14<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,120,124,128,132,136,140<br>144<br><br>6: NCC/Taiwan<br>Supported Channels;<br>1-11<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,120,124,128,132,136,140<br>144<br>149,153,157,161,165<br><br>7: ACMA/AU<br>Supported Channels;<br>1-13<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,132,136,140<br>149,153,157,161,165<br><br>8: KCC/South Korea<br>Supported Channels;<br>1-13<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,120,124,128,132,136,140<br>144<br>149,153,157,161,165<br><br>9: SA/South Africa<br>Supported Channels;<br>1-13<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,120,124,128,132,136,140<br><br>10: Brazil<br>Supported Channels;<br>1-13<br>36,40,44,48<br>52,56,60,64<br>100,104,108,112,116,120,124,128,132,136,140<br>149,153,157,161,165<br> |

<a name="atuwcl" id="atuwcl"></a>
### **8.1.18 AT+UWCL - Wi-Fi Channel List**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWCL=<channel_list>` | Together with the regulatory domain, the channel list determines which channels to used during scanning and connection, a mix of 2.4 and 5 GHz channels is possible. Note that the brackets [ ] must be included in the command, example AT+UWCL=[1,6,11,48,64]<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWCL?` | Read the current channel list |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWCL:<channel_list>` | Current channel list |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| channel\_list | int\_list | Valid length: 1..40 |

<a name="atuwclr" id="atuwclr"></a>
### **8.1.19 AT+UWCLR - Wi-Fi Channel List Reset**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWCLR` | Reset the channel list |

<a name="atuwac" id="atuwac"></a>
### **8.1.20 AT+UWAC - Wi-Fi Active Channels**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAC?` | Get the active channels that are used for scan and connection |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWAC:<channel_list>` | List of active channels |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| channel\_list | int\_list | Valid length: 0..40 |

<a name="atuwmop" id="atuwmop"></a>
### **8.1.21 AT+UWMOP - Set Max Wi-Fi Output Power**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWMOP=<int_dBm>` | Set or read the Wi-Fi Max Output Power for all interfaces.<br>The Output Power is specified in dBm.<br>The valid range is from -10 dBm to +40 dBm but the actual supported range may vary between different products.<br><br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |
| `AT+UWMOP?` | Read current Wi-Fi Max Output Power level. Will return error if the Wi-Fi Max Output Power has not been set<br>and the default power level is used.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWMOP:<int_dBm>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| int\_dBm | integer | TX power level in dBm, integer part.<br><br>Valid values: -10..40 |

<a name="atuwmopc" id="atuwmopc"></a>
### **8.1.22 AT+UWMOPC - Wi-Fi Max Output Power Clear**

Clear any previously set Wi-Fi Max Output Power level, and revert to the default Max Output Power level.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWMOPC` | Clear any previously set Wi-Fi Max Output Power level.<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |

<a name="atuwssc" id="atuwssc"></a>
### **8.1.23 AT+UWSSC - Wi-Fi Station Scan**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSSC` | Initiate synchronous Wi-Fi scan (will lock AT interface until scan has finished) |
| `AT+UWSSC=<scan_mode>[,<ssid>]` | Initiate synchronous Wi-Fi scan (will lock AT interface until scan has finished) |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWSSC:<bssid>,<ssid>,<channel>,<rssi>,<authentication_suites>,<unicast_ciphers>,<group_ciphers>` | Successful scan response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| bssid | mac\_addr | BSSID |
| ssid | string | SSID<br><br>Valid length: 0..32 |
| channel | integer | Channel |
| rssi | integer | RSSI |
| authentication\_suites | integer | Authentication suites. Bit 0 = shared secret, 1 = PSK, 2 = EAP, 3 = WPA, 4 = WPA2, 5 = WPA3 |
| unicast\_ciphers | integer | unicast ciphers. Bit 0 = WEP64, 1 = WEP128, 2 = TKIP, 3 = AES/CCMP |
| group\_ciphers | integer | group ciphers. Bit 0 = WEP64, 1 = WEP128, 2 = TKIP, 3 = AES/CCMP |
| scan\_mode | enumerator | Choose how to scan<br><br>Valid values:<br>0: Active<br>1: Passive<br><br>Default value: Active |

<a name="atuwsst" id="atuwsst"></a>
### **8.1.24 AT+UWSST - Wi-Fi Station Status**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSST=<status_id>` | Read status |
| `AT+UWSST` | Read status |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWSST:<status_id>,<ssid>` | Read response for SSID |
| `+UWSST:<status_id>,<bssid>` | Read response for BSSID |
| `+UWSST:<status_id>,<int_val>` | Read response for Channel, Connection status and RSSI |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| status\_id | enumerator | Valid values:<br>0: SSID of the connected AP<br>1: BSSID of the connected AP<br>2: Active channel<br>3: Connection status, 1 = not connected, 2 = Connected<br>4: RSSI value of the current connection; will return -32768, if not connected. |
| ssid | string | SSID<br><br>Valid length: 0..32 |
| bssid | mac\_addr | BSSID of the connected access point |
| int\_val | integer | RSSI, Connection status  or Channel |

<a name="atuwapa" id="atuwapa"></a>
### **8.1.25 AT+UWAPA - Wi-Fi Access Point Activate**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPA` | Start an access point with the current access point configuration.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |

<a name="atuwapd" id="atuwapd"></a>
### **8.1.26 AT+UWAPD - Wi-Fi Access Point Deactivate**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPD` | Brings down Wi-Fi access point and disconnect all connected stations<br><br>Notes:<br>Can be stored using [AT&W](#atw). |

<a name="atuwapcp" id="atuwapcp"></a>
### **8.1.27 AT+UWAPCP - Wi-Fi AP Connection Parameters**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPCP=<ssid>[,<channel>[,<hidden_ssid>]]` | Sets connection parameters for the AP configuration<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWAPCP?` | Read the current connection parameters |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWAPCP:<ssid>,<channel>,<hidden_ssid>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| ssid | string | SSID<br><br>Valid length: 1..32 |
| channel | enumerator | channel<br><br>Valid values:<br>1: 1<br>2: 2<br>3: 3<br>4: 4<br>5: 5<br>6: 6<br>7: 7<br>8: 8<br>9: 9<br>10: 10<br>11: 11<br>36: 36<br>40: 40<br>44: 44<br>48: 48<br><br>Default value: 6 |
| hidden\_ssid | integer | Hide the SSID of the access point.<br>0: The SSID is included in beacons and broadcast probe responses<br>1: The SSID is left out. Stations must know the SSID to find and connect to the access point<br>Left out: 0 (visible)<br><br><br>Valid values: 0 or 1<br><br>Default value: 0 |

<a name="atuwapsw" id="atuwapsw"></a>
### **8.1.28 AT+UWAPSW - Wi-Fi AP Security WPA**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPSW=<passphrase>[,<wpa_version>]` | Sets WPA parameters for the AP config<br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| passphrase | string | Passphrase to use<br><br>Valid length: 8..63 |
| wpa\_version | enumerator | Valid values:<br>0: WPA 2<br><br>Default value: WPA 2 |

<a name="atuwapso" id="atuwapso"></a>
### **8.1.29 AT+UWAPSO - Wi-Fi AP Security Open**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPSO` | Sets security level to open for the AP config<br><br>Notes:<br>Can be stored using [AT&W](#atw). |

<a name="atuwaps" id="atuwaps"></a>
### **8.1.30 AT+UWAPS - Wi-Fi AP Security**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPS?` | Get the current security configuration for Wi-Fi AP |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWAPS:<security_mode>,<wpa_version>` | Response if security mode is WPA |
| `+UWAPS:<security_mode>` | Response if security mode is Open |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| security\_mode | enumerator | The current security mode.<br><br>Valid values:<br>0: Open security<br>1: WPA security<br>2: EAP-TLS security<br>3: PEAP security<br>4: EAP-TTLS security |
| wpa\_version | enumerator | Valid values:<br>0: WPA 2<br><br>Default value: WPA 2 |

<a name="atuwapcs" id="atuwapcs"></a>
### **8.1.31 AT+UWAPCS - Wi-Fi Access Point Connected Stations**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPCS?` | Get a list of connected stations. One response will be sent for each connected station |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWAPCS:<mac>` | A station that is connected to the access point |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mac | mac\_addr | MAC address of the connected Wi-Fi Station |

<a name="atuwapnst" id="atuwapnst"></a>
### **8.1.32 AT+UWAPNST - Wi-Fi Access Point Network Status**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWAPNST=<net_status_id>` | Show current status of Wi-Fi station network interface |
| `AT+UWAPNST?` | Show current status of Wi-Fi station network interface |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWAPNST:<net_status_id>,<net_status_val>` | Send for every applicable status |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| net\_status\_id | enumerator | Valid values:<br>0: The current IPv4 address.<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>1: The current subnet mask<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>2: The current gateway<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>3: The current primary DNS server<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>4: The current secondary DNS server<br>Note: If network is down this will be 0.0.0.0 regardless of IP setting<br><br>5: The current IPv6 link local address<br>Note: If network is down this will be [0000:0000:0000:0000:0000:0000:0000:0000] regardless of IP setting<br> |
| net\_status\_val | ip\_addr | IP address |

<a name="atuwsroe" id="atuwsroe"></a>
### **8.1.33 AT+UWSROE - Wi-Fi Station Roaming Enable/Disable**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSROE=<roaming>` | Set Wi-Fi station roaming enabled or disabled.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSROE?` | Get Wi-Fi station roaming enabled or disabled |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWSROE:<roaming>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| roaming | enumerator | Valid values:<br>0: Disable roaming<br>1: Enable roaming<br><br>Default value: 0 |

<a name="atuwsros" id="atuwsros"></a>
### **8.1.34 AT+UWSROS - Wi-Fi Station Roaming Settings**

Get and set Wi-Fi roaming related settings


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UWSROS0=<roaming_scanning_threshold>` | Write the threshold for when to start roaming background scanning, in dBm.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSROS0?` | Read Connection Interval minium. |
| `AT+UWSROS1=<roaming_switch_limit>` | Write the roaming switch limit.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSROS1?` | Read roaming switch limit. |
| `AT+UWSROS2=<roaming_scan_interval>` | Write the interval in milliseconds to trigger roaming background scan.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSROS2?` | Read roaming scan interval |
| `AT+UWSROS3=<roaming_aggressive>` | Set aggressive roaming to enabled or disabled. When this option is disabled (default), roaming will perform a connection handover if an newly found Access Point has an RSSI of <roaming_scanning_threshold> + <roaming_switch_limit> dB or better. When this option is enabled, roaming will perform a connection handover if an newly found Access Point has an RSSI that is at least <roaming_switch_limit> dB above its current value.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSROS3?` | Get aggressive roaming enabled or disabled. |
| `AT+UWSROS4=<roaming_delay_time>` | Write the delay time roaming waits before performing handover.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSROS4?` | Read roaming delay time. |
| `AT+UWSROS5=<roaming_channels>` | Set whether to perform roaming on all channels. If set to false the wifi station will only scan the channel used in the current connection. If all access points uses the same channel, roaming on this channel only will give a much faster and less intrusive roaming.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UWSROS5?` | Read whether to perform roaming on all channels. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UWSROS0:<roaming_scanning_threshold>` | Successful read of background scanning threshold. |
| `+UWSROS1:<roaming_switch_limit>` | Successful read of roaming switch limit |
| `+UWSROS2:<roaming_scan_interval>` | Successful read of roaming scan interval in milliseconds. |
| `+UWSROS3:<roaming_aggressive>` | Successful read response |
| `+UWSROS4:<roaming_delay_time>` | Successful read of roaming delay. |
| `+UWSROS5:<roaming_channels>` | Successful read. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| roaming\_scanning\_threshold | integer | Threshold in dBm where background scanning for roaming is started<br><br>Valid values: -95..0<br><br>Default value: -70 |
| roaming\_switch\_limit | integer | Switch limit<br><br>Valid values: 1..50<br><br>Default value: 10 |
| roaming\_scan\_interval | integer | Scan interval<br><br>Valid values: 100..3600000<br><br>Default value: 5000 |
| roaming\_aggressive | enumerator | Valid values:<br>0: Disable aggressive roaming<br>1: Enable aggressive roaming<br><br>Default value: 0 |
| roaming\_delay\_time | integer | Roaming delay<br><br>Valid values: 0..30000<br><br>Default value: 0 |
| roaming\_channels | enumerator | Roaming on all channels or current channel<br><br>Valid values:<br>0: Roaming on current channel<br>1: Roaming on all channels<br><br>Default value: 1 |

<a name="u_82-unsolicited-response-codes" id="u_82-unsolicited-response-codes"></a>
## **8.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UEWLU](#uewlu) | Event Wi-Fi Link Up |
| [+UEWLD](#uewld) | Event Wi-Fi Link Down |
| [+UEWSNU](#uewsnu) | Event Wi-Fi Station Network Up |
| [+UEWSND](#uewsnd) | Event Wi-Fi Station Network Down |
| [+UEWSRSI](#uewsrsi) | Event Wi-Fi Station Roaming Switch Initiated |
| [+UEWSRSF](#uewsrsf) | Event Wi-Fi Station Roaming Switch Failed |
| [+UEWSRSC](#uewsrsc) | Event Wi-Fi Station Roaming Switch Completed |
| [+UEWAPNU](#uewapnu) | Event Wi-Fi Access Point Network Up |
| [+UEWAPND](#uewapnd) | Event Wi-Fi Access Point Network Down |
| [+UEWAPU](#uewapu) | Event Wi-Fi Access Point Up |
| [+UEWAPD](#uewapd) | Event Wi-Fi Access Point Down |
| [+UEWAPSA](#uewapsa) | Event Wi-Fi Access Point Station Associated |
| [+UEWAPSDA](#uewapsda) | Event Wi-Fi Access Point Station Disassociated |

<a name="uewlu" id="uewlu"></a>
### **8.2.1 +UEWLU - Event Wi-Fi Link Up**

This event is sent when Wi-Fi Link goes up


**Syntax**<br>
```+UEWLU:<wlan_handle>,<bssid>,<channel>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| bssid | mac\_addr | BSSID of the connected access point |
| channel | integer | Connected channel |

<a name="uewld" id="uewld"></a>
### **8.2.2 +UEWLD - Event Wi-Fi Link Down**

This event is sent when Wi-Fi Link goes down


**Syntax**<br>
```+UEWLD:<wlan_handle>,<reason>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| reason | integer | Standard 802.11 reason codes |

<a name="uewsnu" id="uewsnu"></a>
### **8.2.3 +UEWSNU - Event Wi-Fi Station Network Up**

This event is sent when Wi-Fi Station network is up


**Syntax**<br>
```+UEWSNU```

<a name="uewsnd" id="uewsnd"></a>
### **8.2.4 +UEWSND - Event Wi-Fi Station Network Down**

This event is sent when Wi-Fi Station network is down


**Syntax**<br>
```+UEWSND```

<a name="uewsrsi" id="uewsrsi"></a>
### **8.2.5 +UEWSRSI - Event Wi-Fi Station Roaming Switch Initiated**

This event is sent during Wi-Fi Station Roaming when AP switch is initiated


**Syntax**<br>
```+UEWSRSI```

<a name="uewsrsf" id="uewsrsf"></a>
### **8.2.6 +UEWSRSF - Event Wi-Fi Station Roaming Switch Failed**

This event is sent during Wi-Fi Station Roaming when the switch to the new AP failed. After this event the module will try to reconnect to the configured SSID


**Syntax**<br>
```+UEWSRSF```

<a name="uewsrsc" id="uewsrsc"></a>
### **8.2.7 +UEWSRSC - Event Wi-Fi Station Roaming Switch Completed**

This event is sent during Wi-Fi Station Roaming when AP switch is completed


**Syntax**<br>
```+UEWSRSC:<wlan_handle>,<bssid>,<channel>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| wlan\_handle | integer | Handle to use for Wi-Fi config and connection<br><br>Valid values: 0 only |
| bssid | mac\_addr | BSSID of the connected access point |
| channel | integer | Connected channel |

<a name="uewapnu" id="uewapnu"></a>
### **8.2.8 +UEWAPNU - Event Wi-Fi Access Point Network Up**

This event is sent when Wi-Fi Access Point network is up


**Syntax**<br>
```+UEWAPNU```

<a name="uewapnd" id="uewapnd"></a>
### **8.2.9 +UEWAPND - Event Wi-Fi Access Point Network Down**

This event is sent when Wi-Fi Access Point network is down


**Syntax**<br>
```+UEWAPND```

<a name="uewapu" id="uewapu"></a>
### **8.2.10 +UEWAPU - Event Wi-Fi Access Point Up**

This event is sent when Wi-Fi Access Point is started


**Syntax**<br>
```+UEWAPU```

<a name="uewapd" id="uewapd"></a>
### **8.2.11 +UEWAPD - Event Wi-Fi Access Point Down**

This event is sent when Wi-Fi Access Point is stopped


**Syntax**<br>
```+UEWAPD```

<a name="uewapsa" id="uewapsa"></a>
### **8.2.12 +UEWAPSA - Event Wi-Fi Access Point Station Associated**

This event is sent when a Wi-Fi station has associated with the Wi-Fi Access point


**Syntax**<br>
```+UEWAPSA:<mac>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mac | mac\_addr | Mac address of the connected Wi-Fi station |

<a name="uewapsda" id="uewapsda"></a>
### **8.2.13 +UEWAPSDA - Event Wi-Fi Access Point Station Disassociated**

This event is sent when a Wi-Fi station has disassociated with the Wi-Fi Access point


**Syntax**<br>
```+UEWAPSDA:<mac>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mac | mac\_addr | MAC address of the connected Wi-Fi station |

<a name="socket" id="socket"></a>
# **9 Socket**

The socket AT commands are used for creating and interfacing TCP/UDP sockets.
A maximum of 8 sockets can be open at the same time, including listening sockets.


<a name="u_91-at-commands" id="u_91-at-commands"></a>
## **9.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+USOCR](#atusocr) | Create Socket |
| [AT+USOPCR](#atusopcr) | Create Persistent Socket |
| [AT+USOTLS](#atusotls) | Socket TLS |
| [AT+USOC](#atusoc) | Socket Connect |
| [AT+USOP](#atusop) | Socket Persistent |
| [AT+USOPR](#atusopr) | Socket Persistent Remove |
| [AT+USOPL](#atusopl) | Socket Persistent List |
| [AT+USORM](#atusorm) | Socket Receive Mode |
| [AT+USOWS](#atusows) | Socket Write String |
| [AT+USOWB](#atusowb) | Socket Write Binary |
| [AT+USOCL](#atusocl) | Close socket |
| [AT+USORS](#atusors) | Socket Read String |
| [AT+USORB](#atusorb) | Socket Read Binary |
| [AT+USOE](#atusoe) | Socket Error |
| [AT+USOB](#atusob) | Socket Bind |
| [AT+USOL](#atusol) | Socket Listen |
| [AT+USORF](#atusorf) | Socket Read From |
| [AT+USORFS](#atusorfs) | Socket ReceiveFrom String |
| [AT+USORFB](#atusorfb) | Socket ReceiveFrom Binary |
| [AT+USOSTS](#atusosts) | Socket SendTo String |
| [AT+USOSTB](#atusostb) | Socket SendTo Binary |
| [AT+USOPA](#atusopa) | Socket Peer Address |
| [AT+USOST](#atusost) | Socket Status |
| [AT+USOO](#atusoo) | Socket Options |
| [AT+USOH](#atusoh) | Socket Host by Name |
| [AT+USOMG](#atusomg) | Socket Multicast Group |

<a name="atusocr" id="atusocr"></a>
### **9.1.1 AT+USOCR - Create Socket**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOCR=<protocol>[,<pref_ip_ver>]` | Creates a socket and associates it with the specified protocol (TCP or UDP).<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOCR:<socket_handle>` | Successful creation of socket. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| protocol | enumerator | IP protocol.<br><br>Valid values:<br>6: TCP<br>17: UDP |
| pref\_ip\_ver | enumerator | Selects the preferred IP address type to use.<br><br>Valid values:<br>0: IPv4 address.<br>1: IPv6 address.<br><br>Default value: 0 |
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |

<a name="atusopcr" id="atusopcr"></a>
### **9.1.2 AT+USOPCR - Create Persistent Socket**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOPCR=<protocol>[,<pref_ip_ver>]` | Creates a persistent socket and associates it with the specified protocol (TCP or UDP).<br>A persistent socket will automatically re-connect when connection is lost.<br>It can also be stored so that the connection initiated on boot.<br><br><br>Notes:<br>Can be stored using [AT&W](#atw). |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOPCR:<socket_handle>` | Successful creation of persistent socket. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| protocol | enumerator | IP protocol.<br><br>Valid values:<br>6: TCP<br>17: UDP |
| pref\_ip\_ver | enumerator | Selects the preferred IP address type to use.<br><br>Valid values:<br>0: IPv4 address.<br>1: IPv6 address.<br><br>Default value: 0 |
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |

<a name="atusotls" id="atusotls"></a>
### **9.1.3 AT+USOTLS - Socket TLS**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOTLS=<socket_handle>,<tls_version>[,<ca_name>[,<client_cert_name>,<client_key_name>]]` | Add a TLS context to a socket. This is only valid for TCP client sockets. |
| `AT+USOTLS=<socket_handle>` | Get the TLS context information for a socket. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOTLS:<socket_handle>,<tls_version>,<ca_name>,<client_cert_name>,<client_key_name>` | Successful response with the TLS context information for the specified socket. The response includes the TLS version, CA name, client certificate name, and client key name. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| tls\_version | enumerator | TLS version to use<br><br>Valid values:<br>0: Disable TLS<br>1: TLS 1.2<br>2: TLS 1.3<br>3: TLS 1.2 or 1.3 (negotiate highest) |
| ca\_name | string | Name of the certificate authority (CA) certificate to use<br><br>Valid length: 1..32 |
| client\_cert\_name | string | Name of the client certificate to use<br><br>Valid length: 1..32 |
| client\_key\_name | string | Name of the private key for client certificate<br><br>Valid length: 1..32 |

<a name="atusoc" id="atusoc"></a>
### **9.1.4 AT+USOC - Socket Connect**

For a TCP socket, this command will perform the TCP negotiation (3-way handshake) to open a connection and for a UDP socket this command will just declare the remote host address and port for later use with other socket operations.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOC=<socket_handle>,<host_address>,<remote_port>` | Establish a peer-to-peer connection to the specified remote host on the given remote port. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| host\_address | string | Remote host IP address or domain name of the remote host.<br><br>Valid length: 0..128 |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |


**Notes**<br>
This command is non-blocking by default (can be configured with [AT+USOO](#atusoo)).

**Notes for TCP sockets:**  
When socket is non-blocking (default), a connection is not fully set up until [+UESOC](#uesoc) URC is received.

**Notes for UDP sockets:**  
Errors will not be reported prior to an attempt to write or read data on the socket.
Since UDP is connectionless no [+UESOC](#uesoc) event will be sent, instead as soon as this command return OK the socket is ready for reading/writing data.


<a name="atusop" id="atusop"></a>
### **9.1.5 AT+USOP - Socket Persistent**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOP=<socket_handle>,<host_address>,<remote_port>` | Configure a TCP link with automatic re-connection. As opposed to [AT+USOC](#atusoc), this command will not initiate<br>a connection directly but is used for configuring a link that is automatically setup on boot.<br><br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| host\_address | string | Remote host IP address or domain name.<br><br>Valid length: 0..128 |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |


**Example**<br>
Example of setting up a persistent TCP client connection that is loaded on boot:
AT+USOPCR=6,0
AT+USOP=100,"192.168.0.10",30123
AT&W
AT+CPWROFF
Please note that WiFi must also be setup.



**Notes**<br>
Only one configuration is supported at the moment.


<a name="atusopr" id="atusopr"></a>
### **9.1.6 AT+USOPR - Socket Persistent Remove**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOPR=<config_id>` | Removes an persistent socket configuration created by [AT+USOPCR](#atusopcr).<br><br><br>Notes:<br>Can be stored using [AT&W](#atw). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| config\_id | integer | Configuration ID |


**Notes**<br>
The corresponding socket will be automatically closed.

<a name="atusopl" id="atusopl"></a>
### **9.1.7 AT+USOPL - Socket Persistent List**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOPL?` | List all persistent socket configurations.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOPL:<socket_handle>,<host_address>,<remote_port>,<local_port>` | The response for each persistent configuration. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| host\_address | string | Remote host IP address or domain name of the remote host.<br><br>Valid length: 0..128 |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |
| local\_port | integer | Local port used by the socket, range 1-65535. 0 means there is no local port configured, a random port will be assigned by the system.<br><br>Valid values: 0..65535 |
| config\_id | integer | Configuration ID. |

<a name="atusorm" id="atusorm"></a>
### **9.1.8 AT+USORM - Socket Receive Mode**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USORM=<read_mode>` | Set the mode in which you would like to receive data in AT mode.<br><br><br>Notes:<br>Any created sockets or created persistent sockets will use the same receive mode as was configured when they were created<br>Requires [AT&W](#atw) and a reboot before taking effect. |
| `AT+USORM?` | Read the current receive mode |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USORM:<read_mode>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| read\_mode | enumerator | Modes to read data in AT<br><br>Valid values:<br>0: Buffered mode<br>1: Direct String mode<br>2: Direct Binary Mode |

<a name="atusows" id="atusows"></a>
### **9.1.9 AT+USOWS - Socket Write String**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOWS=<socket_handle>,<string_data>` | Writes string data to the specified socket.<br>The command can be used for both TCP and UDP sockets after calling [AT+USOC](#atusoc). <br>If socket is not ready to be written, generic negative error will be returned. <br>Check BSD errno (see BSD standard) by calling [AT+USOE](#atusoe).<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOWS:<socket_handle>,<written_length>` | Successful write response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| string\_data | string | Data encoded as ascii chars.<br><br>Valid length: 0..1000 |
| written\_length | integer | Data length that was written. |


**Notes**<br>
This command is non-blocking.

The command may respond writing less data than what was passed to the command.
This means that the socket transmit buffer is currently full and data not successfully written must be retransmitted later.


<a name="atusowb" id="atusowb"></a>
### **9.1.10 AT+USOWB - Socket Write Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOWB=<socket_handle>{binary_data}` | Writes binary data to the specified socket in binary mode. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOWB:<socket_handle>,<written_length>` | Successful write response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| binary\_data | binary | The data to write. |
| written\_length | integer | Data length that was actually written to socket. |


**Notes**<br>
This command is non-blocking.

It accepts up to 1460 bytes of binary data. The command may report that fewer bytes were written than supplied; this indicates the socket transmit buffer is full and any unwritten data must be retransmitted later.


<a name="atusocl" id="atusocl"></a>
### **9.1.11 AT+USOCL - Close socket**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOCL=<socket_handle>` | Closes the specified socket.<br><br>The command blocks the AT command interface until the completion of the socket close operation.<br>When this function returns OK the socket is cleaned up and fully closed.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier to be used for any future operation on that socket.<br><br>Valid values: 0..256 |

<a name="atusors" id="atusors"></a>
### **9.1.12 AT+USORS - Socket Read String**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USORS=<socket_handle>,<length>` | Reads the specified amount of data from the specified socket.<br>Note that the data should include no null terminator characters.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USORS:<socket_handle>,<length>,<string_data>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| length | integer | Number of bytes to read.<br><br>Valid values: 1..1000 |
| string\_data | string | Data encoded as ascii chars.<br><br>Valid length: 0..1000 |


**Notes**<br>
This command is non-blocking.

<a name="atusorb" id="atusorb"></a>
### **9.1.13 AT+USORB - Socket Read Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USORB=<socket_handle>,<length>` | Reads the specified amount of data from the specified socket in binary mode.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USORB:<socket_handle>{binary_data}` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| length | integer | Number of bytes to read.<br><br>Valid values: 1..1460 |
| binary\_data | binary | The available data. Please note that the number of bytes may be less than requested. |

<a name="atusoe" id="atusoe"></a>
### **9.1.14 AT+USOE - Socket Error**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOE` | Retrieves the last error that occurred in any socket operation, stored in the socket errno. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOE:<error_code>` | Successful response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| error\_code | integer | BSD error code. See BSD standard for error code definitions. |

<a name="atusob" id="atusob"></a>
### **9.1.15 AT+USOB - Socket Bind**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOB=<socket_handle>,<local_port>` | Binds the specified socket to the specified local port. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| local\_port | integer | Local port of service, range 1-65535. Port numbers below 1024 are not recommended since they are usually reserved<br><br>Valid values: 1..65535 |

<a name="atusol" id="atusol"></a>
### **9.1.16 AT+USOL - Socket Listen**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOL=<socket_handle>[,<port>]` | Sets the specified socket in listening mode on the specified port of service, waiting for incoming connections (TCP) or data (UDP). |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| port | integer | Port of service, range 1-65535. Port numbers below 1024 are not recommended since they are usually reserved<br><br>Valid values: 1..65535 |


**Notes**<br>
The port parameter is deprecated and may be ignored in future releases. It is kept for backwards compatibility. New implementations should bind the local port using [AT+USOB](#atusob), then call AT+USOL=<socket_handle> without a port parameter. If the port is specified, the socket will listen on the specified port. If the port is not specified, the socket will listen on the port it was bound to (if it was bound). If the socket was not bound, the port will be automatically assigned by the system. If the port parameter is specified and the socket is already bound, this command will return an error.
For UDP sockets, this command corresponds directly to the [AT+USOB](#atusob) command, which binds the socket to the specified port.

<a name="atusorf" id="atusorf"></a>
### **9.1.17 AT+USORF - Socket Read From (obsolete)**

> **Obsolete:** This AT command is replaced by [AT+USORFS](#atusorfs) and will be removed in a future release.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USORF=<socket_handle>,<length>` | Reads the specified amount of data from the specified UDP socket. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USORF:<socket_handle>,<remote_ip>,<remote_port>,<length>,<string_data>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| length | integer | Number of bytes to read.<br><br>Valid values: 1..1000 |
| remote\_ip | ip\_addr | The ip address of the remote peer. |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |
| string\_data | string | Data encoded as ascii chars.<br><br>Valid length: 0..1000 |

<a name="atusorfs" id="atusorfs"></a>
### **9.1.18 AT+USORFS - Socket ReceiveFrom String**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USORFS=<socket_handle>,<length>` | Reads the specified amount of data from the specified UDP socket. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USORFS:<socket_handle>,<remote_ip>,<remote_port>,<length>,<string_data>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| length | integer | Number of bytes to read.<br><br>Valid values: 1..1000 |
| remote\_ip | ip\_addr | The ip address of the remote peer. |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |
| string\_data | string | Data encoded as ascii chars.<br><br>Valid length: 0..1000 |

<a name="atusorfb" id="atusorfb"></a>
### **9.1.19 AT+USORFB - Socket ReceiveFrom Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USORFB=<socket_handle>,<length>` | Reads the specified amount of data from the specified UDP socket.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USORFB:<socket_handle>,<remote_ip>,<remote_port>{binary_data}` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| length | integer | Number of bytes to read.<br><br>Valid values: 1..1460 |
| remote\_ip | ip\_addr | The ip address of the remote peer. |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |
| binary\_data | binary | The available data. Please note that the number of bytes may be less than requested. |

<a name="atusosts" id="atusosts"></a>
### **9.1.20 AT+USOSTS - Socket SendTo String**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOSTS=<socket_handle>,<remote_ip>,<remote_port>,<string_data>` | Sends string data to the specified UDP socket. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOSTS:<socket_handle>,<written_length>` | Successful write response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| remote\_ip | ip\_addr | The ip address of the remote peer. |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |
| string\_data | string | Data encoded as ascii chars.<br><br>Valid length: 0..1000 |
| written\_length | integer | Data length that was written. |

<a name="atusostb" id="atusostb"></a>
### **9.1.21 AT+USOSTB - Socket SendTo Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOSTB=<socket_handle>,<remote_ip>,<remote_port>{binary_data}` | Sends binary data to the specified UDP socket. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOSTB:<socket_handle>,<written_length>` | Successful write response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| remote\_ip | ip\_addr | The ip address of the remote peer. |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |
| binary\_data | binary | The data to write. |
| written\_length | integer | Data length that was written. |


**Notes**<br>
This command accepts up to 1460 bytes of binary data.


<a name="atusopa" id="atusopa"></a>
### **9.1.22 AT+USOPA - Socket Peer Address**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOPA=<socket_handle>` | Get the address of remote peer. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOPA:<socket_handle>,<remote_ip>,<remote_port>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| remote\_ip | ip\_addr | The ip address of the remote peer. |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |

<a name="atusost" id="atusost"></a>
### **9.1.23 AT+USOST - Socket Status**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOST=<socket_handle>` | Get the status of a specific socket. |
| `AT+USOST?` | List status for all created sockets. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOST:<socket_handle>,<protocol>,<status>` | Successful response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| protocol | enumerator | IP protocol.<br><br>Valid values:<br>6: TCP<br>17: UDP |
| status | enumerator | Valid values:<br>0: Not Connected<br>1: Listening<br>2: Connected |

<a name="atusoo" id="atusoo"></a>
### **9.1.24 AT+USOO - Socket Options**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOO=<socket_handle>,<option>,<value>` | Set a socket option. See available options below. |
| `AT+USOO=<socket_handle>,<option>` | Read a socket option for a socket |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOO:<socket_handle>,<option>,<value>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| option | enumerator | Available options to set<br><br>Valid values:<br>0: Turn on/off No delay feature for TCP sockets.<br>Integer flag: 0 = off (i.e. Nagle algorithm enabled), 1 = on  (i.e. Nagle algorithm disabled)<br>Default: to 0<br><br>1: Set socket to be blocking or non blocking.<br>Integer flag: 0 = off, 1 = on.<br>Sockets are non-blocking by default (Note that read/write will always be non-blocking).<br>Can only be set while the socket is in a non connected state.<br>Note: Only valid for non-persistent TCP sockets, will have no effect on UDP sockets<br><br>2: Keep connections alive by sending keepalive probes.<br>Integer flag: 0 = off, 1 = on.<br>To calculate the keepalive time us this formula KeepIdle + (KeepIntvl * KeepCnt).<br>Defaults to 1.<br>Note: Only valid for TCP sockets.<br><br>3: Set Keep Idle value for the socket.<br>This specifies the amount of time (in sec) that the connection must be idle before sending keepalive probes (if keepalive is enabled).<br>Defaults to 3.<br>Note: Only valid for TCP sockets.<br><br>4: Set keep alive interval value for the socket. This is the time in seconds between two successive keepalive retransmissions. <br>Defaults to 3.<br>Note: Only valid for TCP sockets.<br><br>5: Set keep alive counter value for the socket.<br>The number of unanswered probes required to force closure of the socket.<br>Defaults to 3.<br>Note: Only valid for TCP sockets.<br><br>6: Set broadcast capability for UDP sockets.<br>Integer flag: 0 = off, 1 = on.<br>When enabled, allows sending and receiving UDP packets to/from broadcast addresses.<br>Defaults to 0 (disabled).<br>Note: Only valid for UDP sockets.<br> |
| value | integer | See option parameter |

<a name="atusoh" id="atusoh"></a>
### **9.1.25 AT+USOH - Socket Host by Name**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOH=<host_name>` | Does a DNS lookup of a host name and returns the IP address. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USOH:<host_ip>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| host\_name | string | Name to lookup.<br><br>Valid length: 0..128 |
| host\_ip | ip\_addr | The ip address of the host. |

<a name="atusomg" id="atusomg"></a>
### **9.1.26 AT+USOMG - Socket Multicast Group**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USOMG=<socket_handle>,<group_action>,<multicast_addr>` | Join or leave a multicast group for the specified socket.<br>This command is used to subscribe to multicast addresses for<br>receiving multicast datagrams.<br>Example: 224.0.0.251 (IPv4) or [ff02:0000:0000:0000:0000:0000:0000:00fb] (IPv6).<br><br><br>Notes:<br>The socket must be created and bound before joining a multicast group.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| group\_action | enumerator | Join or leave the multicast group.<br><br>Valid values:<br>0: Leave the multicast group.<br>1: Join the multicast group. |
| multicast\_addr | ip\_addr | The multicast IP address to join or leave (e.g. 224.0.0.251 for IPv4, [ff02:0000:0000:0000:0000:0000:0000:00fb] for IPv6). |

<a name="u_92-unsolicited-response-codes" id="u_92-unsolicited-response-codes"></a>
## **9.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UESOC](#uesoc) | Event Socket Connection |
| [+UESODA](#uesoda) | Event Socket Data Available |
| [+UESODS](#uesods) | Event Socket Data String |
| [+UESODSF](#uesodsf) | Event Socket Data String From |
| [+UESODB](#uesodb) | Event Socket Data Binary |
| [+UESODBF](#uesodbf) | Event Socket Data Binary From |
| [+UESOCL](#uesocl) | Event Socket Closed |
| [+UESOIC](#uesoic) | Event Socket Incoming Connection |

<a name="uesoc" id="uesoc"></a>
### **9.2.1 +UESOC - Event Socket Connection**

Event is sent out after a successful connection to a remote peer.


**Syntax**<br>
```+UESOC:<socket_handle>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |


**Notes**<br>
TCP only.

<a name="uesoda" id="uesoda"></a>
### **9.2.2 +UESODA - Event Socket Data Available**

Data is available to be read. This will be sent out when using the buffered data mode.


**Syntax**<br>
```+UESODA:<socket_handle>,<number_bytes>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| number\_bytes | integer | Number of bytes available to read. If socket is a UDP socket this number refers to the size of the next datagram. |

<a name="uesods" id="uesods"></a>
### **9.2.3 +UESODS - Event Socket Data String**

Incoming on TCP socket data represented as a string.


**Syntax**<br>
```+UESODS:<socket_handle>,<string_data>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| string\_data | string | Data encoded as ascii chars.<br><br>Valid length: 0..1000 |

<a name="uesodsf" id="uesodsf"></a>
### **9.2.4 +UESODSF - Event Socket Data String From**

Incoming on UDP socket data represented as a string.


**Syntax**<br>
```+UESODSF:<socket_handle>,<remote_ip>,<remote_port>,<string_data>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| remote\_ip | ip\_addr | The ip address of the remote peer. |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |
| string\_data | string | Data encoded as ascii chars.<br><br>Valid length: 0..1000 |

<a name="uesodb" id="uesodb"></a>
### **9.2.5 +UESODB - Event Socket Data Binary**

Incoming on TCP socket data represented as binary data.


**Syntax**<br>
```+UESODB:<socket_handle>{binary_data}```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| binary\_data | binary | The received data. |

<a name="uesodbf" id="uesodbf"></a>
### **9.2.6 +UESODBF - Event Socket Data Binary From**

Incoming on UDP socket data represented as binary data.


**Syntax**<br>
```+UESODBF:<socket_handle>,<remote_ip>,<remote_port>{binary_data}```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |
| remote\_ip | ip\_addr | The ip address of the remote peer. |
| remote\_port | integer | The port of the remote peer.<br><br>Valid values: 1..65535 |
| binary\_data | binary | The received data. |

<a name="uesocl" id="uesocl"></a>
### **9.2.7 +UESOCL - Event Socket Closed**

Event is sent out either when a socket was closed (by the remote or timed out) or when a connection to a remote peer has failed.
When this event is sent out the socket has been fully closed and the handle can be re-used.



**Syntax**<br>
```+UESOCL:<socket_handle>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| socket\_handle | integer | Socket identifier be used for any operation on that socket. |


**Notes**<br>
If there are unread data available, this event will not be sent out until all data has been read.

<a name="uesoic" id="uesoic"></a>
### **9.2.8 +UESOIC - Event Socket Incoming Connection**

This event is sent when there is an incoming connection for a server socket.


**Syntax**<br>
```+UESOIC:<listening_socket_handle>,<remote_ip>,<socket_handle>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| listening\_socket\_handle | integer | The handle of the listening server socket that accepted the connection. |
| remote\_ip | ip\_addr | The ip address of the remote peer. |
| socket\_handle | integer | The handle of the new connected socket. Use this for any further operations on the connection. |

<a name="mqtt" id="mqtt"></a>
# **10 MQTT**

MQTT Commands

<a name="u_101-at-commands" id="u_101-at-commands"></a>
## **10.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UMQCP](#atumqcp) | MQTT Connection Parameters |
| [AT+UMQC](#atumqc) | MQTT Connect to Broker |
| [AT+UMQKA](#atumqka) | MQTT Keep Alive |
| [AT+UMQLWT](#atumqlwt) | MQTT Last Will and Testament |
| [AT+UMQTLS](#atumqtls) | MQTT TLS Configuration |
| [AT+UMQDC](#atumqdc) | MQTT Disconnect |
| [AT+UMQPS](#atumqps) | MQTT Publish String |
| [AT+UMQPB](#atumqpb) | MQTT Publish Binary |
| [AT+UMQS](#atumqs) | MQTT Subscribe |
| [AT+UMQRS](#atumqrs) | MQTT Read String |
| [AT+UMQRB](#atumqrb) | MQTT Read Binary |

<a name="atumqcp" id="atumqcp"></a>
### **10.1.1 AT+UMQCP - MQTT Connection Parameters**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQCP=<mqtt_id>,<hostname>,<port>[,<client_id>[,<username>[,<password>]]]` | Set the MQTT connection parameters.<br><br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UMQCP=<mqtt_id>` | Get the MQTT connection parameters.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMQCP:<mqtt_id>,<hostname>,<port>,<client_id>,<username>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| hostname | string | Hostname or IP address of the broker<br><br>Valid length: 0..128 |
| port | integer | The port of the broker<br><br>Valid values: 1..65535 |
| client\_id | string | Client ID. Can be left empty to let the broker decide<br><br>Valid length: 0..128 |
| username | string | Valid length: 0..128 |
| password | string | Valid length: 0..128 |


**Notes**<br>
Empty strings for username and password mean they will not be used during the connection.

<a name="atumqc" id="atumqc"></a>
### **10.1.2 AT+UMQC - MQTT Connect to Broker**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQC=<mqtt_id>` | Connect to a broker using the MQTT config ID. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |

<a name="atumqka" id="atumqka"></a>
### **10.1.3 AT+UMQKA - MQTT Keep Alive**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQKA=<mqtt_id>,<keep_alive>` | Set keepalive timeout for MQTT the MQTT config<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UMQKA=<mqtt_id>` | Get keepalive timeout for MQTT config |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMQKA:<mqtt_id>,<keep_alive>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| keep\_alive | integer | MQTT keepalive in seconds. If set to 0, no keepalive is used<br><br>Valid values: 0..65535<br><br>Default value: 60 |

<a name="atumqlwt" id="atumqlwt"></a>
### **10.1.4 AT+UMQLWT - MQTT Last Will and Testament**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQLWT=<mqtt_id>,<topic>,<will_msg>[,<qos>[,<retain>]]` | Add last will and testament configuration for the client<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UMQLWT=<mqtt_id>` | Get last will and testament configuration for the client |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMQLWT:<mqtt_id>,<topic>,<will_msg>,<qos>,<retain>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| topic | string | Topic name or filter (wildcard allowed)<br><br>Valid length: 0..256 |
| will\_msg | string | Valid length: 0..256 |
| qos | enumerator | Quality of Service (QoS) for the message or topic<br><br>Valid values:<br>0: At most once<br>1: At least once<br>2: Exactly once<br><br>Default value: 0 |
| retain | enumerator | Retain flag for message<br><br>Valid values:<br>0: Do not retain message on broker<br>1: Retain message on broker<br><br>Default value: 0 |

<a name="atumqtls" id="atumqtls"></a>
### **10.1.5 AT+UMQTLS - MQTT TLS Configuration**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQTLS=<mqtt_id>,<tls_version>[,<ca_name>[,<client_cert_name>,<client_key_name>]]` | Setup MQTT TLS config. Certs do not have to be uploaded until connection.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UMQTLS=<mqtt_id>` | Get TLS config |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMQTLS:<mqtt_id>,<tls_version>,<ca_name>,<client_cert_name>,<client_key_name>` | Successful read response |
| `+UMQTLS:<mqtt_id>,<tls_version>` | Successful read response with TLS off |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| tls\_version | enumerator | TLS version to use<br><br>Valid values:<br>0: Disable TLS<br>1: TLS 1.2<br>2: TLS 1.3<br>3: TLS 1.2 or 1.3 (negotiate highest) |
| ca\_name | string | Name of the certificate authority (CA) certificate to use<br><br>Valid length: 1..32 |
| client\_cert\_name | string | Name of the client certificate to use<br><br>Valid length: 1..32 |
| client\_key\_name | string | Name of the private key for client certificate<br><br>Valid length: 1..32 |

<a name="atumqdc" id="atumqdc"></a>
### **10.1.6 AT+UMQDC - MQTT Disconnect**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQDC=<mqtt_id>` | Disconnect the MQTT client from the broker.<br>Note that the disconnection is not complete until the [+UEMQDC](#uemqdc) URC arrives.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |

<a name="atumqps" id="atumqps"></a>
### **10.1.7 AT+UMQPS - MQTT Publish String**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQPS=<mqtt_id>,<qos>,<retain>,<topic>,<message>` | Publish an MQTT message in string format to the specified topic. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMQPS:<mqtt_id>,<packet_id>` | Successful publish response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| qos | enumerator | Quality of Service (QoS) for the message or topic<br><br>Valid values:<br>0: At most once<br>1: At least once<br>2: Exactly once<br><br>Default value: 0 |
| retain | enumerator | Retain flag for message<br><br>Valid values:<br>0: Do not retain message on broker<br>1: Retain message on broker<br><br>Default value: 0 |
| topic | string | Topic name or filter (wildcard allowed)<br><br>Valid length: 0..256 |
| message | string | MQTT message<br><br>Valid length: 0..1000 |
| packet\_id | integer | Packet ID of the message |

<a name="atumqpb" id="atumqpb"></a>
### **10.1.8 AT+UMQPB - MQTT Publish Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQPB=<mqtt_id>,<qos>,<retain>,<topic>{binary_data}` | Publish an MQTT message in binary format to the specified topic. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMQPB:<mqtt_id>,<packet_id>` | Successful publish response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| qos | enumerator | Quality of Service (QoS) for the message or topic<br><br>Valid values:<br>0: At most once<br>1: At least once<br>2: Exactly once<br><br>Default value: 0 |
| retain | enumerator | Retain flag for message<br><br>Valid values:<br>0: Do not retain message on broker<br>1: Retain message on broker<br><br>Default value: 0 |
| topic | string | Topic name or filter (wildcard allowed)<br><br>Valid length: 0..256 |
| binary\_data | binary | The MQTT message data. |
| packet\_id | integer | Packet ID of the message |

<a name="atumqs" id="atumqs"></a>
### **10.1.9 AT+UMQS - MQTT Subscribe**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQS=<mqtt_id>,<subscribe_action>,<topic>[,<qos>]` | Subscribe or unsubscribe to/from MQTT topic. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| subscribe\_action | enumerator | Subscribe or unsubscribe action<br><br>Valid values:<br>0: Subscribe to topic<br>1: Unsubscribe from topic |
| topic | string | Topic name or filter (wildcard allowed)<br><br>Valid length: 0..256 |
| qos | enumerator | Quality of Service (QoS) for the message or topic<br><br>Valid values:<br>0: At most once<br>1: At least once<br>2: Exactly once<br><br>Default value: 0 |

<a name="atumqrs" id="atumqrs"></a>
### **10.1.10 AT+UMQRS - MQTT Read String**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQRS=<mqtt_id>` | Read available MQTT message in string format. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMQRS:<mqtt_id>,<topic>,<message_len>,<message>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| topic | string | Topic name or filter (wildcard allowed)<br><br>Valid length: 0..256 |
| message\_len | integer | Length of the MQTT message |
| message | string | MQTT message<br><br>Valid length: 0..1000 |

<a name="atumqrb" id="atumqrb"></a>
### **10.1.11 AT+UMQRB - MQTT Read Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMQRB=<mqtt_id>` | Read available MQTT message in binary format. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMQRB:<mqtt_id>,<topic>{binary_data}` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| topic | string | Topic name or filter (wildcard allowed)<br><br>Valid length: 0..256 |
| binary\_data | binary | The MQTT message data. The maximum size of the binary data is 5000 bytes. |

<a name="u_102-unsolicited-response-codes" id="u_102-unsolicited-response-codes"></a>
## **10.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UEMQC](#uemqc) | Event MQTT Connected |
| [+UEMQDC](#uemqdc) | Event MQTT Disconnected |
| [+UEMQDA](#uemqda) | Event MQTT Data Available |
| [+UEMQDD](#uemqdd) | Event MQTT Data Dropped |
| [+UEMQPC](#uemqpc) | Event MQTT Publish Completed |
| [+UEMQSC](#uemqsc) | Event MQTT Subscribe Completed |

<a name="uemqc" id="uemqc"></a>
### **10.2.1 +UEMQC - Event MQTT Connected**

Connected to MQTT broker


**Syntax**<br>
```+UEMQC:<mqtt_id>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |

<a name="uemqdc" id="uemqdc"></a>
### **10.2.2 +UEMQDC - Event MQTT Disconnected**

Disconnected from MQTT Broker


**Syntax**<br>
```+UEMQDC:<mqtt_id>,<disconnect_reason>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| disconnect\_reason | integer | Disconnection reason |

<a name="uemqda" id="uemqda"></a>
### **10.2.3 +UEMQDA - Event MQTT Data Available**


**Syntax**<br>
```+UEMQDA:<mqtt_id>,<message_len>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| message\_len | integer | Length of the MQTT message |

<a name="uemqdd" id="uemqdd"></a>
### **10.2.4 +UEMQDD - Event MQTT Data Dropped**


**Syntax**<br>
```+UEMQDD:<mqtt_id>,<message_len>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| message\_len | integer | Length of the MQTT message |

<a name="uemqpc" id="uemqpc"></a>
### **10.2.5 +UEMQPC - Event MQTT Publish Completed**


**Syntax**<br>
```+UEMQPC:<mqtt_id>,<packet_id>,<message_len>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| packet\_id | integer | Packet ID of the message |
| message\_len | integer | Length of the MQTT message |

<a name="uemqsc" id="uemqsc"></a>
### **10.2.6 +UEMQSC - Event MQTT Subscribe Completed**


**Syntax**<br>
```+UEMQSC:<mqtt_id>,<subscribe_action>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mqtt\_id | integer | MQTT Config ID<br><br>Valid values: 0 only |
| subscribe\_action | enumerator | Subscribe or unsubscribe action<br><br>Valid values:<br>0: Subscribe to topic<br>1: Unsubscribe from topic |

<a name="security" id="security"></a>
# **11 Security**

Security AT commands

<a name="u_111-at-commands" id="u_111-at-commands"></a>
## **11.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+USECR](#atusecr) | Security Certificate Remove |
| [AT+USECUB](#atusecub) | Security Certificate Upload Binary |
| [AT+USECL](#atusecl) | Security Certificates List |
| [AT+USECD](#atusecd) | Security Certificates Details |
| [AT+USETE](#atusete) | Security TLS Extensions |

<a name="atusecr" id="atusecr"></a>
### **11.1.1 AT+USECR - Security Certificate Remove**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USECR=<cert_type>,<name>` | Remove a single X.509 certificate or private key. |
| `AT+USECR` | Remove all X.509 certificates and private keys. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| cert\_type | enumerator | Valid values:<br>0: Root certificate<br>1: Client certificate<br>2: Client private key |
| name | string | Valid length: 1..32 |

<a name="atusecub" id="atusecub"></a>
### **11.1.2 AT+USECUB - Security Certificate Upload Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USECUB=<cert_type>,<name>{binary_data}` | Write an X.509 certificate or private key using binary transfer. |
| `AT+USECUB=<cert_type>,<name>,<password>{binary_data}` | Write an X.509 certificate or private key with password using binary transfer. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| cert\_type | enumerator | Valid values:<br>0: Root certificate<br>1: Client certificate<br>2: Client private key |
| name | string | Valid length: 1..32 |
| binary\_data | binary | The certificate data. |
| password | string | Decryption password; applicable only for PKCS8 encrypted client private keys. The maximum length is 64 characters.<br>NOTE: Supported Encryption method for private keys is AES only<br><br><br>Valid length: 1..64 |


**Notes**<br>
Note that the size of the certificate can be maximum 15360 bytes and that maximum 8 certs (or cert chains) can be stored simultaneously

<a name="atusecl" id="atusecl"></a>
### **11.1.3 AT+USECL - Security Certificates List**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USECL?` | Read all uploaded certificate names |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USECL:<cert_type>,<name>` | Successful read response. Note that there will be one response per certificate |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| cert\_type | enumerator | Valid values:<br>0: Root certificate<br>1: Client certificate<br>2: Client private key |
| name | string | Valid length: 1..32 |

<a name="atusecd" id="atusecd"></a>
### **11.1.4 AT+USECD - Security Certificates Details**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USECD=<name>` | Read certificate details |
| `AT+USECD=<name>,<cert_detail_id>` | Read certificate details |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USECD:<cert_detail_id>,<hex_value>` | Read response for hex values |
| `+USECD:<cert_detail_id>,<int_value>` | Read response for certificate size |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| name | string | Valid length: 1..32 |
| cert\_detail\_id | enumerator | Valid values:<br>0: The fingerprint of the certificate, returns hex_value<br>1: The size of the certificate, returns int_value<br>2: Certificate not valid before date, returns hex_value<br>3: Certificate not valid after date, returns hex_value |
| hex\_value | byte\_array | Hex value |
| int\_value | integer | Integer value |

<a name="atusete" id="atusete"></a>
### **11.1.5 AT+USETE - Security TLS Extensions**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USETE0=<enabled>` | Turn Server Name Indication TLS extension on and off on a system level<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+USETE0?` | Read Server Name Indication setting |
| `AT+USETE1=<enabled>` | Turn Handshake Fragmentation TLS extension on and off on a system level<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+USETE1?` | Read Handshake Fragmentation setting |
| `AT+USETE?` | Read all TLS extension settings |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USETE0:<enabled>` | Successful read response |
| `+USETE1:<enabled>` | Successful read response |
| `+USETE:<extension>,<enabled>` | Successful read response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| enabled | enumerator | Valid values:<br>0: Disabled<br>1: Enabled |
| extension | enumerator | Valid values:<br>0: Server Name Extension<br>1: Handshake fragmentation |

<a name="sps" id="sps"></a>
# **12 SPS**

SPS - Serial Port Service

<a name="u_121-at-commands" id="u_121-at-commands"></a>
## **12.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+USPSC](#atuspsc) | SPS Connect |
| [AT+USPS](#atusps) | SPS - Enable/Disable Service |
| [AT+USPSWS](#atuspsws) | SPS Write String |
| [AT+USPSWB](#atuspswb) | SPS Write Binary |
| [AT+USPSRM](#atuspsrm) | SPS Receive Mode |
| [AT+USPSRS](#atuspsrs) | SPS Read String |
| [AT+USPSRB](#atuspsrb) | SPS Read Binary |

<a name="atuspsc" id="atuspsc"></a>
### **12.1.1 AT+USPSC - SPS Connect**

SPS connect on connected Bluetooth device


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USPSC=<conn_handle>[,<flow_control>]` | SPS connect on connected Bluetooth device |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer |
| flow\_control | integer | Flow control: 0 - no flow control, 1 - flow control |

<a name="atusps" id="atusps"></a>
### **12.1.2 AT+USPS - SPS - Enable/Disable Service**

Enable or disable the SPS service. SPS Service will use the security mode set in [AT+UBTBSM](#atubtbsm)


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USPS=<service_option>` | Enables or disable the SPS Service.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+USPS?` | Read if the SPS service is enabled or disabled. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USPS:<service_option>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| service\_option | enumerator | Valid values:<br>0: This option disables the SPS service after saving the configuration and restarting the device. (Default)<br>1: This option enables the SPS service directly.<br>If this option is set, and the configuration is saved,<br>SPS will be enabled after reboot.<br> |

<a name="atuspsws" id="atuspsws"></a>
### **12.1.3 AT+USPSWS - SPS Write String**

Write to a peer through SPS


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USPSWS=<conn_handle>,<string_data>` | Write SPS data |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USPSWS:<conn_handle>,<written_length>` | Successful write response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer which has SPS enabled |
| string\_data | string | Data encoded as ascii chars.<br><br>Valid length: 1..1000 |
| written\_length | integer | Data length that was written. |

<a name="atuspswb" id="atuspswb"></a>
### **12.1.4 AT+USPSWB - SPS Write Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USPSWB=<conn_handle>{binary_data}` | Writes the specified amount of data to the specified SPS connection in binary mode. Max 1000 bytes.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USPSWB:<conn_handle>,<written_length>` | Successful write response |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer which has SPS enabled |
| binary\_data | binary | The data to write. |
| written\_length | integer | Data length that was written. |

<a name="atuspsrm" id="atuspsrm"></a>
### **12.1.5 AT+USPSRM - SPS Receive Mode**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USPSRM=<read_mode>` | Set the mode in which to receive SPS data in AT mode.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+USPSRM?` | Read mode set. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USPSRM:<read_mode>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| read\_mode | enumerator | Modes to read data in AT<br><br>Valid values:<br>0: Buffered mode<br>1: Direct String mode<br>2: Direct Binary Mode |

<a name="atuspsrs" id="atuspsrs"></a>
### **12.1.6 AT+USPSRS - SPS Read String**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USPSRS=<conn_handle>,<length>` | Reads the specified amount of data from given connection handle.<br>Note that the data should include no null terminator characters.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USPSRS:<conn_handle>,<length>,<string_data>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer |
| length | integer | Data bytes to read.<br><br>Valid values: 0..1000 |
| string\_data | string | SPS data in string format |

<a name="atuspsrb" id="atuspsrb"></a>
### **12.1.7 AT+USPSRB - SPS Read Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+USPSRB=<conn_handle>,<length>` | Reads the specified amount of data from the specified connection handle in binary mode.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+USPSRB:<conn_handle>{binary_data}` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer |
| length | integer | Data bytes to read.<br><br>Valid values: 0..1000 |
| binary\_data | binary | The available data. Please note that the number of bytes may be less than requested. |

<a name="u_122-unsolicited-response-codes" id="u_122-unsolicited-response-codes"></a>
## **12.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UESPSC](#uespsc) | Event SPS Connection |
| [+UESPSDC](#uespsdc) | Event SPS Disconnection |
| [+UESPSDS](#uespsds) | Event SPS Data String |
| [+UESPSDB](#uespsdb) | Event SPS Data Binary |
| [+UESPSDA](#uespsda) | Event SPS Data Available |

<a name="uespsc" id="uespsc"></a>
### **12.2.1 +UESPSC - Event SPS Connection**

Event response for SPS Connect. Upon a successful SPS connection, conn_handle will contain the connection handle of the remote peer.


**Syntax**<br>
```+UESPSC:<conn_handle>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer |

<a name="uespsdc" id="uespsdc"></a>
### **12.2.2 +UESPSDC - Event SPS Disconnection**

Event response for SPS Connect. Upon a SPS disconnection, conn_handle will contain the connection handle of the remote peer.


**Syntax**<br>
```+UESPSDC:<conn_handle>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer |

<a name="uespsds" id="uespsds"></a>
### **12.2.3 +UESPSDS - Event SPS Data String**

Unsolicited event containing SPS data as a string received from remote peer.


**Syntax**<br>
```+UESPSDS:<conn_handle>,<string_data>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer |
| string\_data | string | SPS data in string format |

<a name="uespsdb" id="uespsdb"></a>
### **12.2.4 +UESPSDB - Event SPS Data Binary**

Unsolicited event containing SPS data in binary format.


**Syntax**<br>
```+UESPSDB:<conn_handle>{binary_data}```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer |
| binary\_data | binary | The received data. |

<a name="uespsda" id="uespsda"></a>
### **12.2.5 +UESPSDA - Event SPS Data Available**

Unsolicited event containing the number of received bytes to read.


**Syntax**<br>
```+UESPSDA:<conn_handle>,<number_bytes>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conn\_handle | integer | Connection handle of remote peer |
| number\_bytes | integer | Number of bytes available to read. |

<a name="transparent" id="transparent"></a>
# **13 Transparent**

Transparent Mode AT commands. In transparent mode all data that is sent from the host to the UART is
forwarded to the socket or SPS link that is configured for transparent mode, and the all data that arrives
on this link is sent to the UART.
Transparent mode is limited to one link at a time.


<a name="u_131-at-commands" id="u_131-at-commands"></a>
## **13.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UTM](#atutm) | Transparent Mode |
| [AT+UTMP](#atutmp) | Transparent Mode Persistent |
| [AT+UTMPC](#atutmpc) | Transparent Mode Persistent Clear |

<a name="atutm" id="atutm"></a>
### **13.1.1 AT+UTM - Transparent Mode**

Use this command to directly switch to transparent mode for a specific SPS link or a socket.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UTM=<link_type>,<handle>` | Enter Transparent Mode |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| link\_type | enumerator | Valid values:<br>0: BLE SPS Link<br>1: Socket |
| handle | integer | For SPS links, set this to the connection handle<br>For sockets, set this to the socket handle<br> |

<a name="atutmp" id="atutmp"></a>
### **13.1.2 AT+UTMP - Transparent Mode Persistent**

This command is used for automatically setting up a transparent mode connection on boot.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UTMP=<link_type>,<config_id>` | Set persistent transparent mode for link<br><br>Notes:<br>Requires [AT&W](#atw) and a reboot before taking effect. |
| `AT+UTMP?` | Get current persistent transparent mode configuration |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UTMP:<link_type_read>,<config_id>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| link\_type | enumerator | Valid values:<br>0: BLE SPS Link<br>1: Socket |
| config\_id | integer | For SPS, set this to the config_id returned by [AT+UBTP](#atubtp).<br>For sockets, set this to the config_id returned by [AT+USOP](#atusop). |
| link\_type\_read | enumerator | Valid values:<br>-1: No link type set<br>0: BLE SPS Link<br>1: Socket |

<a name="atutmpc" id="atutmpc"></a>
### **13.1.3 AT+UTMPC - Transparent Mode Persistent Clear**

Clears the persistent link configuration for transparent mode.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UTMPC` | Clears persistent transparent mode settings<br><br>Notes:<br>Can be stored using [AT&W](#atw). |

<a name="diagnostics" id="diagnostics"></a>
# **14 Diagnostics**

Diagnostics Tools

<a name="u_141-at-commands" id="u_141-at-commands"></a>
## **14.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UDGP](#atudgp) | Diagnostics Ping |
| [AT+UDGSP](#atudgsp) | Diagnostics Stop Ping |
| [AT+UDGI](#atudgi) | Diagnostics Iperf |

<a name="atudgp" id="atudgp"></a>
### **14.1.1 AT+UDGP - Diagnostics Ping**

Send a ping command.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UDGP=<destination>[,<count>]` | Sends a ping command to a destination address every second, repeating it (count) times. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| destination | string | Destination host to send a ping call to in the form of an IPv4 address (i.e. 192.168.1.10) or hostname (i.e. www.u-blox.com).<br><br>Valid length: 4..80 |
| count | integer | The number of pings (or packets) that will be transmitted. 0 means ping continuously.<br><br>Valid values: 0..65535<br><br>Default value: 4 |

<a name="atudgsp" id="atudgsp"></a>
### **14.1.2 AT+UDGSP - Diagnostics Stop Ping**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UDGSP` | This command will stop any ping in progress.<br><br><br>Notes:<br>The command is asynchronous, and the ping will not be interrupted immediately, but right after the next ping packet has a response, which might take a few seconds if the packet response times out. This command always returns OK and does nothing if there is no ping in progress. |

<a name="atudgi" id="atudgi"></a>
### **14.1.3 AT+UDGI - Diagnostics Iperf**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UDGI=<iperf_action>,<protocol_type>[,<role>,<port>,<report_interval>[,<time_boundary>,<ip_addr>[,<length>[,<bandwidth>[,<bidirectional>]]]]]` | Start/stop IPERF 2 server/client<br><br>Notes:<br>- The peer must run iperf 2; iperf 3 is not compatible.<br>- Supported: TCP client, TCP server and UDP server. Up to 4 streams can run at the same time.<br>- Not supported: UDP client and bidirectional tests. Starting them returns ERROR. Peer options that need a connection back from the module, such as -d and -r, are not supported either.<br>- Servers listen on IPv4 only. A server handles one client connection or one UDP stream, then stops.<br>- The UDP server does not measure lost datagrams, out-of-order datagrams or jitter, and reports them as zero.<br>- +UEDGIC is sent when each stream ends. KBytes are 1024 bytes and Kbits/s are 1000 bits/s. There are no interval reports.<br>- Stop ends all running streams.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| iperf\_action | enumerator | Action<br><br>Valid values:<br>1: Start iperf<br>2: Stop iperf |
| protocol\_type | enumerator | IP protocol<br><br>Valid values:<br>1: TCP<br>2: UDP |
| role | enumerator | Role<br><br>Valid values:<br>1: Server<br>2: Client |
| port | integer | Port. 0 selects 5001. |
| report\_interval | integer | Interval reports are not supported, ignored. |
| time\_boundary | integer | Test time in seconds, 0 for 10 seconds. Client only. Ignored if role is server |
| ip\_addr | ip\_addr | IP address to connect to. Client only. Ignored if role is server |
| length | integer | Size of packets.<br><br>Valid values: 1..1460<br><br>Default value: 1460 |
| bandwidth | integer | Bandwidth to be used for UDP. Not supported, ignored. |
| bidirectional | enumerator | Bidirectional flag. Client only. Ignored if role is server<br><br>Valid values:<br>0: Off<br>1: On. Not supported, the command returns ERROR. |

<a name="u_142-unsolicited-response-codes" id="u_142-unsolicited-response-codes"></a>
## **14.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UEDGPC](#uedgpc) | Event Ping Complete |
| [+UEDGP](#uedgp) | Event Ping Response |
| [+UEDGIC](#uedgic) | Event Iperf Complete |

<a name="uedgpc" id="uedgpc"></a>
### **14.2.1 +UEDGPC - Event Ping Complete**

Event is sent out with a summary of the ping results after all packets are transmitted.


**Syntax**<br>
```+UEDGPC:<transmitted_packets>,<received_packets>,<packet_loss_rate>,<avg_response_time>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| transmitted\_packets | integer | Total number of packets transmitted successfully. |
| received\_packets | integer | Total number of packets received successfully. |
| packet\_loss\_rate | integer | Packet loss rate in percentage between transmitted and received packets. |
| avg\_response\_time | integer | Average ping response time in milliseconds. |

<a name="uedgp" id="uedgp"></a>
### **14.2.2 +UEDGP - Event Ping Response**

Event is sent out when a single ping has a result.


**Syntax**<br>
```+UEDGP:<ping_response>,<response_time>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| ping\_response | enumerator | Ping Response result. 0 - ping failed, 1 - ping successful<br><br>Valid values:<br>0: Ping failed.<br>1: Ping succeeded. |
| response\_time | integer | Ping response time in milliseconds. |

<a name="uedgic" id="uedgic"></a>
### **14.2.3 +UEDGIC - Event Iperf Complete**

Event is sent out with a summary of the results when an iperf client or server
stream ends.



**Syntax**<br>
```+UEDGIC:<protocol_type>,<role>,<iperf_status>,<transferred>,<duration>,<throughput>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| protocol\_type | enumerator | IP protocol<br><br>Valid values:<br>1: TCP<br>2: UDP |
| role | enumerator | Role<br><br>Valid values:<br>1: Server<br>2: Client |
| iperf\_status | enumerator | Status of the stream.<br><br>Valid values:<br>0: The stream completed.<br>1: The stream could not be set up or failed during the transfer. |
| transferred | integer | Total amount of data sent (client) or received (server) in KBytes. |
| duration | integer | Duration of the transfer in milliseconds. |
| throughput | integer | Average throughput in Kbits/s. |

<a name="network-time" id="network-time"></a>
# **15 Network Time**

Network Time AT commands

<a name="u_151-at-commands" id="u_151-at-commands"></a>
## **15.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UNTE](#atunte) | Set/Get NTP client status |
| [AT+UNTSC](#atuntsc) | Set/Get NTP servers |

<a name="atunte" id="atunte"></a>
### **15.1.1 AT+UNTE - Set/Get NTP client status**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UNTE=<client_status>` | Enable/disable NTP client<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UNTE?` | Read NTP client status |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UNTE:<client_status>` | NTP client status |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| client\_status | enumerator | Enable/disable NTP client<br><br>Valid values:<br>0: (Factory default) Disable NTP client<br>1: Enable NTP client using NTP servers configured by AT+UNTSC<br>2: Enable NTP client using NTP servers configured by DHCP if exists, otherwise use NTP servers configured by AT+UNTSC |

<a name="atuntsc" id="atuntsc"></a>
### **15.1.2 AT+UNTSC - Set/Get NTP servers**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UNTSC=<ntp_server_id>,<ntp_server_address>` | Set NTP servers<br><br>Notes:<br>To remove this NTP server address, set it to empty string ("")<br>Can be stored using [AT&W](#atw). |
| `AT+UNTSC?` | Read the information of NTP servers currently being used<br><br>Notes:<br>the NTP servers could come from DHCP offer or be configured via AT+UNTSC depending on the NTP client configuration and network environment. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UNTSC:<ntp_server_id>,<ntp_server_address>,<ntp_server_ip>,<reachable>` | NTP server information |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| ntp\_server\_id | integer | NTP server<br><br>Valid values: 0..4 |
| ntp\_server\_address | string | NTP server address (Fully Qualified Domain name or IP address) |
| ntp\_server\_ip | ip\_addr | NTP server IP address |
| reachable | enumerator | NTP server reachability<br><br>Valid values:<br>0: NTP server is unreachable<br>1: NTP server is reachable |

<a name="http" id="http"></a>
# **16 HTTP**

HTTP Commands.

Redirect following is enabled by default and can be disabled with
[AT+UHTCFRE](#atuhtcfre) to return redirect responses without following them.
Redirects (301, 302, 303, 307, 308) are followed automatically, up to
five hops, and only the final response is reported. POST is followed as
GET without the body for 301, 302 and 303, and PUT or DELETE for 303;
other redirects of these methods are reported. A redirect is also
reported if it goes from HTTPS to HTTP, if its Location is not an http or
https URL or relative reference, if it targets an IPv6 address, if its
Location field is not complete in the first data received for the
response (at most 1000 bytes), if a custom header is configured, or if it
arrives before the request body is sent.
A redirect is also reported if its target cannot be connected to, or
closes the connection without a response.
Configured header fields are dropped when the redirect changes origin,
and body-specific fields when it switches to GET.
While a redirect is followed, other commands for the session return an
error, and connections and disconnections are not reported with
+UEHTCDC. AT+UHTCDC cancels the redirect, and no response is reported.


<a name="u_161-at-commands" id="u_161-at-commands"></a>
## **16.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UHTCFRE](#atuhtcfre) | HTTP Client Follow Redirect Enable/Disable |
| [AT+UHTCCP](#atuhtccp) | HTTP Client Connection Parameters |
| [AT+UHTCTLS](#atuhtctls) | HTTP Client TLS Configuration |
| [AT+UHTCDC](#atuhtcdc) | HTTP Client Disconnect |
| [AT+UHTCGH](#atuhtcgh) | HTTP Client Get Header |
| [AT+UHTCGBB](#atuhtcgbb) | HTTP Client Get Body Binary |
| [AT+UHTCGBS](#atuhtcgbs) | HTTP Client Get Body String |
| [AT+UHTCRHAF](#atuhtcrhaf) | HTTP Client Request Header Add Field |
| [AT+UHTCRHCS](#atuhtcrhcs) | HTTP Client Request Header Custom String |
| [AT+UHTCRHC](#atuhtcrhc) | HTTP Client Request Header Clear |
| [AT+UHTCRP](#atuhtcrp) | HTTP Client Request Path |
| [AT+UHTCRG](#atuhtcrg) | HTTP Client Request GET |
| [AT+UHTCRGH](#atuhtcrgh) | HTTP Client Request GET Header |
| [AT+UHTCRD](#atuhtcrd) | HTTP Client Request DELETE |
| [AT+UHTCRDH](#atuhtcrdh) | HTTP Client Request DELETE Header |
| [AT+UHTCRPOS](#atuhtcrpos) | HTTP Client Request POST String |
| [AT+UHTCRPOB](#atuhtcrpob) | HTTP Client Request POST Binary |
| [AT+UHTCRPOH](#atuhtcrpoh) | HTTP Client Request POST Header |
| [AT+UHTCRPUS](#atuhtcrpus) | HTTP Client Request PUT String |
| [AT+UHTCRPUB](#atuhtcrpub) | HTTP Client Request PUT Binary |
| [AT+UHTCRPUH](#atuhtcrpuh) | HTTP Client Request PUT Header |

<a name="atuhtcfre" id="atuhtcfre"></a>
### **16.1.1 AT+UHTCFRE - HTTP Client Follow Redirect Enable/Disable**

Enable or disable automatic redirect following for all HTTP sessions.
Enabled by default. Changes apply to subsequent requests and can be stored with
[AT&W](#atw) to retain the setting after restart.
The setting is retained across requests, disconnects and connection
parameter changes.
The setting can be changed while a request or redirect chain is active.
When disabled, the redirect response and its headers are returned without
following the Location.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCFRE=<enabled>` | Set automatic redirect following. |
| `AT+UHTCFRE?` | Read automatic redirect following. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCFRE:<enabled>` | Current redirect following setting. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| enabled | enumerator | Valid values:<br>0: Disabled<br>1: Enabled |

<a name="atuhtccp" id="atuhtccp"></a>
### **16.1.2 AT+UHTCCP - HTTP Client Connection Parameters**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCCP=<session_id>,<host>[,<port>]` | Set the HTTP connection parameters.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| host | string | The host for the http session<br><br>Valid length: 0..300 |
| port | integer | The port for the http session<br><br>Valid values: 0..65535 |

<a name="atuhtctls" id="atuhtctls"></a>
### **16.1.3 AT+UHTCTLS - HTTP Client TLS Configuration**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCTLS=<session_id>,<tls_version>[,<ca_name>[,<client_cert_name>,<client_key_name>]]` | Add a TLS context to a http session. |
| `AT+UHTCTLS=<session_id>` | Get the TLS context information for a http session. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCTLS:<session_id>,<tls_version>,<ca_name>,<client_cert_name>,<client_key_name>` | Provides the TLS context information for the specified socket, including the TLS version, CA name, client certificate name, and client key name. This response is returned upon successfully retrieving the TLS configuration. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| tls\_version | enumerator | TLS version to use<br><br>Valid values:<br>0: Disable TLS<br>1: TLS 1.2<br>2: TLS 1.3<br>3: TLS 1.2 or 1.3 (negotiate highest) |
| ca\_name | string | Name of the certificate authority (CA) certificate to use<br><br>Valid length: 1..32 |
| client\_cert\_name | string | Name of the client certificate to use<br><br>Valid length: 1..32 |
| client\_key\_name | string | Name of the private key for client certificate<br><br>Valid length: 1..32 |

<a name="atuhtcdc" id="atuhtcdc"></a>
### **16.1.4 AT+UHTCDC - HTTP Client Disconnect**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCDC=<session_id>` | Disconnects the HTTP session identified by `<session_id>`.<br>Also cancels a redirect that is being followed.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |

<a name="atuhtcgh" id="atuhtcgh"></a>
### **16.1.5 AT+UHTCGH - HTTP Client Get Header**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCGH=<session_id>[,<data_length>]` | Read the HTTP response header up to `<data_length>` bytes. Several calls may be needed to get the complete header, if its larger than `<data_length>` |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCGH:<session_id>,<more_to_read>,<byte_array_data>` | Complete HTTP header data. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| data\_length | integer | Length of the data to be read<br><br>Valid values: 1..1000 |
| more\_to\_read | integer | Indicates if there is more data to be read.<br><br>Valid values: 0 or 1 |
| byte\_array\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |

<a name="atuhtcgbb" id="atuhtcgbb"></a>
### **16.1.6 AT+UHTCGBB - HTTP Client Get Body Binary**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCGBB=<session_id>,<binary_body_length>` | Read the body of the last HTTP response, up to `<data_length>` bytes, as binary data.<br>Can be used several times, until all bytes of the body has been read or the server closes the connection.<br>If there is more data to be read this will be indicated by the response parameter <more_to_read>.<br>The total length of the body may be found in the Content-Length field of the header.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCGBB:<session_id>,<more_to_read>{binary_data}` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| binary\_body\_length | integer | Maximum number of binary body bytes to read<br><br>Valid values: 1..2048 |
| more\_to\_read | integer | Indicates if there is more data to be read.<br><br>Valid values: 0 or 1 |
| binary\_data | binary | The available data. Please note that the number of bytes may be less than requested. |

<a name="atuhtcgbs" id="atuhtcgbs"></a>
### **16.1.7 AT+UHTCGBS - HTTP Client Get Body String**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCGBS=<session_id>,<data_length>` | Read the body of the last HTTP response, up to `<data_length>` bytes, as string data.<br>Can be used several times, until all bytes of the body has been read or the server closes the connection.<br>If there is more data to be read this will be indicated by the response parameter <more_to_read>.<br>The total length of the body may be found in the Content-Length field of the header.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCGBS:<session_id>,<more_to_read>,<data_length>,<byte_array_data>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| data\_length | integer | Length of the data to be read<br><br>Valid values: 1..1000 |
| more\_to\_read | integer | Indicates if there is more data to be read.<br><br>Valid values: 0 or 1 |
| byte\_array\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |

<a name="atuhtcrhaf" id="atuhtcrhaf"></a>
### **16.1.8 AT+UHTCRHAF - HTTP Client Request Header Add Field**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRHAF=<session_id>,<field_name>,<field_value>` | Add a custom header field to the current request. Using this will override any custom header set by {ref:AT+UHTCRHSC}. Up to 10 header fields can be added to one same http request |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| field\_name | string | Valid length: 1..30 |
| field\_value | string | Valid length: 1..70 |


**Notes**<br>
If Content-Length is configured in the request header, multiple calls to **POST** or **PUT** can be used to send
Content-Length bytes of data in one request.

Using this command will replace any header configuration done using {ref:AT+UHTCRHCS}


<a name="atuhtcrhcs" id="atuhtcrhcs"></a>
### **16.1.9 AT+UHTCRHCS - HTTP Client Request Header Custom String**

Set a complete custom header for the HTTP request


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRHCS=<session_id>,<header_data>` | Set a complete custom header for the HTTP request. This will override any configuration made with {ref:AT+UHTCRHAF}. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| header\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |


**Notes**<br>
If Content-Length is configured in the request header, multiple calls to **POST** or **PUT** can be used to send
Content-Length bytes of data in one request.
Using this command will replace any header configuration done using {ref:AT+UHTCRHAF}


<a name="atuhtcrhc" id="atuhtcrhc"></a>
### **16.1.10 AT+UHTCRHC - HTTP Client Request Header Clear**

Clear all current header configurations and use the default generated header


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRHCC=<session_id>` | Clear all header configurations made by {ref:AT+UHTCRHCS} or {ref:AT+UHTCRHAF} for index |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |

<a name="atuhtcrp" id="atuhtcrp"></a>
### **16.1.11 AT+UHTCRP - HTTP Client Request Path**

Configure the path for the current http request


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRP=<session_id>,<path>` | Configure the path for the current http request" |
| `AT+UHTCRP=<session_id>` | Read the configured path for the current http request |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCRP:<session_id>,<path>` | Read the path of the current request. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| path | string | The path to the HTTP request.<br><br>Valid length: 0..300 |

<a name="atuhtcrg" id="atuhtcrg"></a>
### **16.1.12 AT+UHTCRG - HTTP Client Request GET**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRG=<session_id>` | Send a **GET** request to the configured URL with a minimal default header, or using the configured header if there is a configuration. Content-Length will always be 0. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |

<a name="atuhtcrgh" id="atuhtcrgh"></a>
### **16.1.13 AT+UHTCRGH - HTTP Client Request GET Header**

Get the HTTP header that would be used in a **GET** request using the current configuration


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRGH=<session_id>` | Return the HTTP header for a GET request |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCRGH:<session_id>,<header_data>` | Read the path of the current request. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| header\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |

<a name="atuhtcrd" id="atuhtcrd"></a>
### **16.1.14 AT+UHTCRD - HTTP Client Request DELETE**


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRD=<session_id>[,<byte_array_data>]` | Send a **HTTP DELETE** request to the configured URL with a minimal default header, or using the configured header if there is a configuration.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| byte\_array\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |

<a name="atuhtcrdh" id="atuhtcrdh"></a>
### **16.1.15 AT+UHTCRDH - HTTP Client Request DELETE Header**

Get the HTTP header that would be used in a **DELETE** request using the current configuration


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRDH=<session_id>` | Return the HTTP header for a DELETE request |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCRDH:<session_id>,<header_data>` | Read the header of the current request. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| header\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |

<a name="atuhtcrpos" id="atuhtcrpos"></a>
### **16.1.16 AT+UHTCRPOS - HTTP Client Request POST String**

Send a **POST** request with a minimal default header, or using the configured header.
If Content-Length is configured one or more calls to this function can be used to add in total this amount of data. If Content-Length is not set
in the header, then the amount of bytes provided in one call to this function will be used as Content-Length



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRPOS=<session_id>,<byte_array_data>` | Sends an HTTP POST request using a string as body.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| byte\_array\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |

<a name="atuhtcrpob" id="atuhtcrpob"></a>
### **16.1.17 AT+UHTCRPOB - HTTP Client Request POST Binary**

Send a **POST** request with a minimal default header, or using the configured header if there is a configuration.
If Content-Length is configured one or more calls to this function can be used to add in total this amount of data. If Content-Length is not set
in the header, then the amount of bytes provided in one call to this function will be used as Content-Length



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRPOB=<session_id>{binary_data}` | Sends an HTTP POST request using binary data as body.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCRPOB:<session_id>,<written_length>` | Successful write response for POST binary. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| binary\_data | binary |  |
| written\_length | integer | Data length that was written as body. |

<a name="atuhtcrpoh" id="atuhtcrpoh"></a>
### **16.1.18 AT+UHTCRPOH - HTTP Client Request POST Header**

Get the HTTP header that would be used in a **POST** request using the current configuration


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRPOH=<session_id>` | Return the HTTP header for a POST request |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCRPOH:<session_id>,<header_data>` | Read the header of the current request. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| header\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |

<a name="atuhtcrpus" id="atuhtcrpus"></a>
### **16.1.19 AT+UHTCRPUS - HTTP Client Request PUT String**

Send a **PUT** request with a minimal default header, or using the configured header .
If Content-Length is configured one or more calls to this function can be used to add in total this amount of data. If Content-Length is not set
in the header, then the amount of bytes provided in one call to this function will be used as Content-Length



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRPUS=<session_id>,<byte_array_data>` | Sends an HTTP PUT request using a string as body.<br> |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| byte\_array\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |

<a name="atuhtcrpub" id="atuhtcrpub"></a>
### **16.1.20 AT+UHTCRPUB - HTTP Client Request PUT Binary**

Send a **PUT** request with a minimal default header, or using the configured header.
If Content-Length is configured one or more calls to this function can be used to add in total this amount of data. If Content-Length is not set
in the header, then the amount of bytes provided in one call to this function will be used as Content-Length



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRPUB=<session_id>{binary_data}` | Sends an HTTP PUT request using binary data as body.<br> |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCRPUB:<session_id>,<written_length>` | Successful write response for PUT binary. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| binary\_data | binary |  |
| written\_length | integer | Data length that was written as body. |

<a name="atuhtcrpuh" id="atuhtcrpuh"></a>
### **16.1.21 AT+UHTCRPUH - HTTP Client Request PUT Header**

Get the HTTP header that would be used in a **PUT** request using the current configuration


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UHTCRPUH=<session_id>` | Return the HTTP header for a PUT request |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UHTCRPUH:<session_id>,<header_data>` | Read the header of the current request. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| header\_data | string | data encoded as a ascii chars.<br><br>Valid length: 0..1000 |

<a name="u_162-unsolicited-response-codes" id="u_162-unsolicited-response-codes"></a>
## **16.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UEHTCDC](#uehtcdc) | Event HTTP Client Disconnected |
| [+UEHTCRS](#uehtcrs) | Event HTTP Client Request Status |

<a name="uehtcdc" id="uehtcdc"></a>
### **16.2.1 +UEHTCDC - Event HTTP Client Disconnected**

Disconnected from HTTP server


**Syntax**<br>
```+UEHTCDC:<session_id>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |

<a name="uehtcrs" id="uehtcrs"></a>
### **16.2.2 +UEHTCRS - Event HTTP Client Request Status**

Response status from the latest HTTP request. For an automatically
followed redirect chain, this reports only the final response.



**Syntax**<br>
```+UEHTCRS:<session_id>,<status_code>,<description>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| session\_id | integer | Unique http session identifier. Currently only one session is supported, 0.<br><br>Valid values: 0 only |
| status\_code | integer | HTTP status code |
| description | string | Description of the status code |

<a name="mdns" id="mdns"></a>
# **17 mDNS**

mDNS Responder Commands

These commands control the mDNS (Multicast DNS) responder used for DNS-SD
service discovery. This is required for protocols such as Matter, which use
DNS-SD over mDNS to advertise and discover devices on the local network.

The mDNS responder supports both IPv4 and IPv6 (dual-stack).


<a name="u_171-at-commands" id="u_171-at-commands"></a>
## **17.1 AT Commands**

| AT Command | Description |
| ----------|----------|
| [AT+UMDE](#atumde) | mDNS Enable |
| [AT+UMDHN](#atumdhn) | mDNS Host Name |
| [AT+UMDSA](#atumdsa) | mDNS Service Add |
| [AT+UMDSR](#atumdsr) | mDNS Service Remove |
| [AT+UMDSL](#atumdsl) | mDNS Service List |
| [AT+UMDTRA](#atumdtra) | mDNS TXT Record Add |
| [AT+UMDTRR](#atumdtrr) | mDNS TXT Record Remove |
| [AT+UMDTRL](#atumdtrl) | mDNS TXT Record List |
| [AT+UMDTRC](#atumdtrc) | mDNS TXT Record Clear |

<a name="atumde" id="atumde"></a>
### **17.1.1 AT+UMDE - mDNS Enable**

Enable or disable the mDNS responder.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMDE=<enabled>` | Enable or disable the mDNS responder.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UMDE?` | Read the current mDNS responder state. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMDE:<enabled>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| enabled | enumerator | Valid values:<br>0: Disabled<br>1: Enabled |

<a name="atumdhn" id="atumdhn"></a>
### **17.1.2 AT+UMDHN - mDNS Host Name**

Set the hostname the mDNS responder advertises.
The ".local" domain suffix is appended automatically.
If not set, defaults to the Wi-Fi hostname (from [AT+UWHN](#atuwhn)).



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMDHN=<mdns_hostname>` | Set the mDNS hostname.<br><br>Notes:<br>Can be stored using [AT&W](#atw). |
| `AT+UMDHN?` | Read the current mDNS hostname. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMDHN:<mdns_hostname>` | Successful read response. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| mdns\_hostname | string | Hostname advertised via mDNS. The ".local" suffix is appended automatically.<br>If not set, defaults to the Wi-Fi hostname.<br><br><br>Valid length: 1..63 |

<a name="atumdsa" id="atumdsa"></a>
### **17.1.3 AT+UMDSA - mDNS Service Add**

Register a new mDNS/DNS-SD service. Returns a service handle for use
with other mDNS commands. Up to 3 services can
be registered simultaneously.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMDSA=<service_type>,<protocol>,<port>[,<instance_name>]` | Add a service to the mDNS responder. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMDSA:<service_id>` | The service handle for the newly registered service. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| service\_type | string | Service type string, for example matterc, matterd or http.<br>The leading underscore is part of the name as per RFC 6763 and must be included.<br><br><br>Valid length: 1..64 |
| protocol | enumerator | Transport protocol for the service.<br><br>Valid values:<br>0: TCP<br>1: UDP |
| port | integer | Port number the service listens on.<br><br>Valid values: 1..65535 |
| instance\_name | string | Instance name for the service. If omitted or empty, the current mDNS hostname is used.<br>Maximum 63 characters per RFC 6763.<br><br><br>Valid length: 0..63 |
| service\_id | integer | Service handle returned by [AT+UMDSA](#atumdsa). Used to identify a registered service.<br><br>Valid values: 0..3 |

<a name="atumdsr" id="atumdsr"></a>
### **17.1.4 AT+UMDSR - mDNS Service Remove**

Remove a previously registered mDNS/DNS-SD service.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMDSR=<service_id>` | Remove the specified service. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| service\_id | integer | Service handle returned by [AT+UMDSA](#atumdsa). Used to identify a registered service.<br><br>Valid values: 0..3 |

<a name="atumdsl" id="atumdsl"></a>
### **17.1.5 AT+UMDSL - mDNS Service List**

List all currently registered mDNS/DNS-SD services.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMDSL?` | List all registered mDNS services. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMDSL:<service_id>,<service_type>,<protocol>,<port>,<instance_name>` | One line per registered service. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| service\_id | integer | Service handle returned by [AT+UMDSA](#atumdsa). Used to identify a registered service.<br><br>Valid values: 0..3 |
| service\_type | string | Service type string, for example matterc, matterd or http.<br>The leading underscore is part of the name as per RFC 6763 and must be included.<br><br><br>Valid length: 1..64 |
| protocol | enumerator | Transport protocol for the service.<br><br>Valid values:<br>0: TCP<br>1: UDP |
| port | integer | Port number the service listens on.<br><br>Valid values: 1..65535 |
| instance\_name | string | Instance name for the service. If omitted or empty, the current mDNS hostname is used.<br>Maximum 63 characters per RFC 6763.<br><br><br>Valid length: 0..63 |

<a name="atumdtra" id="atumdtra"></a>
### **17.1.6 AT+UMDTRA - mDNS TXT Record Add**

Add a TXT key=value record to a registered service.
Multiple TXT records can be added per service (up to 10).
If a record with the same key already exists it will be replaced.



**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMDTRA=<service_id>,<txt_key>,<txt_value>` | Add or update a TXT record on the specified service. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| service\_id | integer | Service handle returned by [AT+UMDSA](#atumdsa). Used to identify a registered service.<br><br>Valid values: 0..3 |
| txt\_key | string | TXT record key (e.g. "VP", "D", "SII").<br><br>Valid length: 1..64 |
| txt\_value | string | TXT record value.<br><br>Valid length: 0..64 |

<a name="atumdtrr" id="atumdtrr"></a>
### **17.1.7 AT+UMDTRR - mDNS TXT Record Remove**

Remove a specific TXT record from a registered service.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMDTRR=<service_id>,<txt_key>` | Remove the TXT record with the specified key. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| service\_id | integer | Service handle returned by [AT+UMDSA](#atumdsa). Used to identify a registered service.<br><br>Valid values: 0..3 |
| txt\_key | string | TXT record key (e.g. "VP", "D", "SII").<br><br>Valid length: 1..64 |

<a name="atumdtrl" id="atumdtrl"></a>
### **17.1.8 AT+UMDTRL - mDNS TXT Record List**

List all TXT records for a given service.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMDTRL=<service_id>` | List all TXT records for the specified service. |

| <div style="width:350px">Response</div> | Description |
| ----------|----------|
| `+UMDTRL:<service_id>,<txt_key>,<txt_value>` | One line per TXT record. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| service\_id | integer | Service handle returned by [AT+UMDSA](#atumdsa). Used to identify a registered service.<br><br>Valid values: 0..3 |
| txt\_key | string | TXT record key (e.g. "VP", "D", "SII").<br><br>Valid length: 1..64 |
| txt\_value | string | TXT record value.<br><br>Valid length: 0..64 |

<a name="atumdtrc" id="atumdtrc"></a>
### **17.1.9 AT+UMDTRC - mDNS TXT Record Clear**

Remove all TXT records from a registered service.


**Syntax**<br>
| <div style="width:350px">AT Command</div> | Description |
| ----------|----------|
| `AT+UMDTRC=<service_id>` | Clear all TXT records from the specified service. |


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| service\_id | integer | Service handle returned by [AT+UMDSA](#atumdsa). Used to identify a registered service.<br><br>Valid values: 0..3 |

<a name="u_172-unsolicited-response-codes" id="u_172-unsolicited-response-codes"></a>
## **17.2 Unsolicited Response Codes**

| Unsolicited Response Code | Description |
| ----------|----------|
| [+UEMDU](#uemdu) | Event mDNS Up |
| [+UEMDD](#uemdd) | Event mDNS Down |
| [+UEMDCD](#uemdcd) | Event mDNS Conflict Detected |

<a name="uemdu" id="uemdu"></a>
### **17.2.1 +UEMDU - Event mDNS Up**

Emitted when the mDNS responder has started.


**Syntax**<br>
```+UEMDU```

<a name="uemdd" id="uemdd"></a>
### **17.2.2 +UEMDD - Event mDNS Down**

Emitted when the mDNS responder has stopped.


**Syntax**<br>
```+UEMDD```

<a name="uemdcd" id="uemdcd"></a>
### **17.2.3 +UEMDCD - Event mDNS Conflict Detected**

Emitted when an mDNS probing conflict is detected and the name
has been automatically renamed to resolve it.



**Syntax**<br>
```+UEMDCD:<conflict_type>,<previous_name>,<new_name>```


**Defined values**<br>
| Parameter | Type | Description |
| ----------|----------|----------|
| conflict\_type | enumerator | Type of mDNS name conflict.<br><br>Valid values:<br>0: Hostname conflict<br>1: Service instance name conflict |
| previous\_name | string | The name before conflict resolution.<br><br>Valid length: 1..63 |
| new\_name | string | The new name after conflict resolution.<br><br>Valid length: 1..63 |

