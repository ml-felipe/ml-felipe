[`felipe@bcn`](https://ml-felipe.github.io/) `~/ $ whoami`

# Felipe Martínez Lassalle

I’m a computer engineer based in Barcelona. I work mostly in **C and C++** on embedded systems, computer architecture and parallel computing. My bachelor’s thesis explores wearable technology for sports training.

**[Open portfolio ↗](https://ml-felipe.github.io/)** · [CV ↓](https://ml-felipe.github.io/Felipe-Martinez-Lassalle.pdf) · [LinkedIn](https://www.linkedin.com/in/f-martinez-lassalle/) · [Email](mailto:f.martinezlassalle@proton.me)

## `~/projects` Selected work

### [TFT display driver](https://github.com/ml-felipe/tftProto_SPIdriver) · `C` `Raspberry Pi` `SPI`

How do you change the background colour when you can’t read pixels back from the display? I keep a 150 KiB copy of the 240 × 320 screen in memory, swap the colours there and send the result over SPI.

[Watch the hardware demo ↗](https://ml-felipe.github.io/#display) · [Read the driver tests](https://github.com/ml-felipe/tftProto_SPIdriver/blob/main/tests/test_driver.c)

### [Circular FIFO verification](https://github.com/ml-felipe/systemverilog-circular-buffer) · `SystemVerilog`

I used a reference queue to check that values come out in order, even when the pointers wrap around. The testbench runs 36,000 cycles across 12 combinations of width and depth, including resets during transfers.

[See the simulation ↗](https://ml-felipe.github.io/#fifo) · [Read the testbench](https://github.com/ml-felipe/systemverilog-circular-buffer/blob/main/tests/tb_scoreboard.sv)

### [Parallel Mandelbrot renderer](https://github.com/ml-felipe/openmp-mandelbrot) · `C++17` `OpenMP`

A 35-column image split into blocks of 16 leaves three columns in the last block. I fixed a loop that could write past that edge, then checked every pixel and histogram bin against a single-threaded reference. All 162 cases matched.

[Explore the fractal ↗](https://ml-felipe.github.io/#mandelbrot) · [Read the comparison tests](https://github.com/ml-felipe/openmp-mandelbrot/blob/main/tests/check.cpp)

### [ZeOS teaching kernel](https://github.com/ml-felipe/zeos-kernel) · `C` `x86 assembly`

I ran five host-side tests of the `unblock` system call to check how the kernel handles process wake-ups. [See how the scheduler handles a blocked process ↗](https://ml-felipe.github.io/#zeos)

### [AI travel planner](https://github.com/ml-felipe/ai-travel-planning) · `CLIPS` `PDDL`

I used CLIPS to rank destinations by traveller preferences and PDDL to model 14 planning problems with different budgets, time limits and goals. [Explore a route change ↗](https://ml-felipe.github.io/#planner)

## `~/about`

At UPC, I wrote bare-metal C for PIC microcontrollers to sample analogue signals and send readings to a Raspberry Pi over UART. I’ve also worked on [mobile robotics with ROS](https://github.com/ml-felipe/Ros1-MobileRobot-Project) and built a trip recommender in Prolog with my HackUPC team.

Outside engineering, I volunteer at an animal shelter. I look after stray cats and help match them with adopters.
