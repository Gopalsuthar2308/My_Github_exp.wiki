**Write transfer with wait states:**

![Write transfer with wait states](https://user-images.githubusercontent.com/110448382/206102983-88ae61ba-f563-48ee-b88d-2a3bc71f7d8c.png)



During the write transfer operation, the PSEL, PWRITE, PADDR and PWDATA signals are asserted at the T1 clock edge which is called the SETUP cycle. At the next rising edge of the clock T2, the PENABLE signal asserted, This is called the ACCESS cycle.




During an Access phase, when PENABLE is HIGH, the Completer extends the transfer by driving PREADY LOW.

PREADY can take any value when PENABLE is LOW. This ensures that peripherals that have a fixed two cycle
access can tie PREADY HIGH.



At the clock edge T3, PENABLE signal is disabled and if further data transfer is required, a high to low transition occurs on the PREADY signal.



Fig 5 shows how PREADY signal can be delayed during a transfer and how we can use PENABLE Signal to extend the transfer for one more clock cycle by keeping PENABLE Signal high in its state.