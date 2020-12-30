### Memory notes
|_world_.lvl|xbox msh size (MB)|xbox tga size (MB)| c_con lua note |  g_con lua note | campaign lua note|
|-----------|-----------|-----------|------------------------|------------------|----------------|
| cor1.lvl| 3.58|43.7|SetPS2ModelMemory(4056000)|SetPS2ModelMemory(4030000)| StealArtistHeap(400*1024) SetPS2ModelMemory(3800000) |
| dag1.lvl| 0.94|11.3| StealArtistHeap(256*1024) SetPS2ModelMemory(2497152+ 65536 * 0) |     StealArtistHeap(2048 * 1024) SetPS2ModelMemory(2400000)||
| dea1.lvl| 3.87|35.6| StealArtistHeap(650*1024) SetPS2ModelMemory(4200000) |SetPS2ModelMemory(4000000)|SetPS2ModelMemory(4000000)|
| end1.lvl| 0.75|17.2||	StealArtistHeap(1150*1024) SetPS2ModelMemory(2460000)| |
| fel1.lvl| 1.12|28.0|	StealArtistHeap(132*1024)  SetPS2ModelMemory(3200000)| StealArtistHeap(1536 * 1024) SetPS2ModelMemory(3200000)| StealArtistHeap(1024*1024) SetPS2ModelMemory(3200000)|
| geo1.lvl| 1.22|20.6| StealArtistHeap(800 * 1024) SetPS2ModelMemory(3500000) | | StealArtistHeap(256 * 1024) SetPS2ModelMemory(3500000)|
| hot1.lvl| 1.67|11.6| | StealArtistHeap(1024 * 1024)[_PS2_only_] SetPS2ModelMemory(3300000) | StealArtistHeap(1024 * 1024) SetPS2ModelMemory(3300000) |
| kam1.lvl| 1.86|10.9| 	StealArtistHeap(2048 * 1024) SetPS2ModelMemory(3000000) | SetPS2ModelMemory(3600000) | StealArtistHeap(2 * 1024 * 1024) SetPS2ModelMemory(3000000) | 
| kas2.lvl| 1.33|19.7| StealArtistHeap(800 * 1024) SetPS2ModelMemory(3535000) | SetPS2ModelMemory(3550000) | StealArtistHeap(900 * 1024)     SetPS2ModelMemory(3500000) |
| mus1.lvl| 3.03|23.0| SetPS2ModelMemory(3600000) | StealArtistHeap(64 * 1024)  SetPS2ModelMemory(3600000) | StealArtistHeap(256 * 1024)   SetPS2ModelMemory(3600000) |
| myg1.lvl| 3.10|23.3| StealArtistHeap(2048 * 1024) SetPS2ModelMemory(4000000) | StealArtistHeap(2048 * 1024)  SetPS2ModelMemory(4000000)|  StealArtistHeap(1500*1024)  SetPS2ModelMemory(4200000)|
| nab2.lvl| 1.11|15.4| StealArtistHeap(1200 * 1024)  SetPS2ModelMemory(3100000) | StealArtistHeap(1800*1024)  SetPS2ModelMemory(2097152 + 65536 * 10)|     StealArtistHeap(1400*1024) SetPS2ModelMemory(2900000)|
| pol1.lvl| 3.47|33.5| StealArtistHeap(600 * 1024) SetPS2ModelMemory(4100000) | StealArtistHeap(200 * 1024)  SetPS2ModelMemory(4200000) | SetPS2ModelMemory(4100000) |
| tan1.lvl| 4.81|28.4| StealArtistHeap(840000) SetPS2ModelMemory(4990000) | StealArtistHeap(1280*1024) SetPS2ModelMemory(4700000) | |
| tat2.lvl| 1.31|16.1| StealArtistHeap(256 * 1024) SetPS2ModelMemory(2097152 + 65536 * 10) | StealArtistHeap(1024 * 1024) SetPS2ModelMemory(2097152 + 65536 * 10) | |
| tat3.lvl| 3.11|36.7| StealArtistHeap(700*1024) SetPS2ModelMemory(4087000) | StealArtistHeap(950*1024)  SetPS2ModelMemory(3997152) |
| uta1.lvl| 4.28|34.1| StealArtistHeap(1228 * 1024) SetPS2ModelMemory(4380000) | SetPS2ModelMemory(4880000)|  StealArtistHeap(300*1024)   SetPS2ModelMemory(4700000)|
| yav1.lvl| 0.89|15.4| StealArtistHeap(1000*1024)  SetPS2ModelMemory(2600000) | StealArtistHeap(1200*1024) SetPS2ModelMemory(2600000) | StealArtistHeap(1664 * 1024) SetPS2ModelMemory(2428224) |

### Note
These 'sizes' are the total sizes of the .tga  and .msh files after an 'unmunge' operation

### most stolen = 2048*1024

myg1 (has 3.10MB msh, 23.0MB tga) c_con, g_con

kam1 (has 1.86MB msh, 10.9MB tga) c_con 

