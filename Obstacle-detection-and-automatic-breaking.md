[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Obstacle detection and automatic breaking

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a>
</div>

# Obstacle detection and automatic breaking

&nbsp; To run the Obstacle detection and automatic breaking, I'll be using [NVidia](https://www.nvidia.com) [Jetson Nano SoC](https://developer.nvidia.com/embedded/jetson-nano) with a Maxwell GPU architecture with 128 NVIDIA CUDA® cores running and Quad-core ARM Cortex-A57 MPCore processor with 16 GB 64-bit LPDDR4 RAM memory running at 1600MHz 25.6 GB/s. This SoC has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. <br>

<p align="center">
   <img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/VOLVO%20XC60%20XC90%20FRONT%20COLLISION%20WARNING%20CAMERA%2032209885.jpg" height="200">
</p>

&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms this means, in the event of theft, to make a specific open hardware work on another vehicle, it will require replacement of the main microcontroller processing unit without the need of specialized tools and equipment.  