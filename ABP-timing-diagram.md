**Write transfer with wait states:**

![Write transfer with wait states](https://user-images.githubusercontent.com/110448382/206107560-0276f6d1-f4ae-4848-9d61-68e139231999.png)

                        Figure no. : Write transfer with wait states


From T1 to T2 all the signals are LOW so this state is **IDLE** state.  
During the write transfer operation, the PSEL, PWRITE, PADDR and PWDATA signals are asserted at the T3 clock edge which is called the **SETUP** state.   
At the next rising edge of the clock T4, the PENABLE signal asserted, This is called the **ACCESS** state.   
During an Access phase, when PENABLE is HIGH, the slave extends the transfer by driving PREADY LOW. At the clock edge T4 to T6 PENABLE Signal HIGH and PREADY is LOW this is wait state.   
At the clock edge T7 PREADY goes HIGH at that clock cycle transaction completes.    