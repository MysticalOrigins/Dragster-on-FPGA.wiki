# Description of the problem
The objective of our project was to recreate the Atari 2600 game Dragster. We wanted it to be playable using just the buttons and switches on the DE1-SoC, and allow two players to play simultaneously. 

# Background Information
Dragster is a two player racing game where each player tries to reach the finish line as fast as possible without having their engine blow. This is done by trying to shift gears as quickly as possible. The engine can blow if the player holds the gas down for too long. 	

# Design

### Description
The project consists of the following main modules: Controls.v, Dragster.v, Physics.v, scene.v, and vga_driver_to_frame_buffer.v. It also consists of several submodules.

### Dragster.v
The top-level module that instantiates and connects all of the modules needed to run and display the game.

### Graphics and Display
Graphics and display output are handled by scene.v and vga_driver_to_frame_buffer.v. The scene.v module determines where each pixel is placed and which pixels need to change color based on the physics. Its outputs are then passed to vga_driver_to_frame_buffer.v, which displays them on screen.

### Controls 
The controls use the switches and keys on the DE1-SoC. The keys handle movement, and the switches handle reset.

### Physics
Physics.v handles the game logic by calculating the speed and position of each car.

# Results and Conclusion
We ended up with a game very faithful to Dragster. While it isn’t an exact copy, it plays very similarly and matches the aesthetics of it as well. The game can be played by two people at once, using just the keys and switches on the DE1-SoC. It is graphically scaled down compared to the original due to the limited amount of onboard memory. 

# Demo
https://youtu.be/evhY1JXL55A

# Citations

vga_driver.v, vga_driver_to_frame_buf.v, vga_frane.cnx, vga_frame_qip, vga_frame_bb.v, vga_frame_driver.v, vga_frame_inst.v, image.mif, c5_pin_model_dump, were all provided by Dr Peter Jamieson: https://drpeterjamieson.com/ 

Portions of code synthesized by Claude and Gemini.
