The company receives digital image files from customers to be printed and, finally, transformed into graduation albums.

The image processing process was completely manual. This resulted in files that were missing, out of dimension, corrupted or with a very bad image, which were noticed after printing, causing high costs and delays in production.

Another problem was the long time taken to download HDs sent via post office and the large storage capacity needed to store such files.

The process of opening and closing production orders in the ERP was another task that required an operator available around the clock.

The challenge of this project was to reduce the workload of operators for tasks, reduce consumption of storage space and detect possible problems in printing even when entering files, allowing the operator to solve them in the first stage of the process.

To solve this problem, an FTP server was implemented and software was developed to collect files, process images and validate images and interact with the ERP in order to automate some processes such as opening and closing production orders.

This software has a web interface developed in PHP with Laravel framework and automation applications developed in Python.

Instead of the client sending the files in an HD by the Post Office, he can send them directly via FTP.

For the execution of the processes, the products must be previously registered in the production software, informing the measurements of the images for each product.

After defining the budget in the ERP, the operator imports it into the production software, mapping the files for each item to be produced through the PHP interface. The automation app responsible for this process reads the files, resizes and rotates them according to the previously registered product. If there are errors in processing, these will be reported in a log interface. If successful, the operator can, through the web interface, evaluate the files and release the order for printing. An automation app creates the production order in the ERP.

The automation apps send the images to a third-party correction software and recover them corrected back to the file structure, close the PDF, according to information registered in the product interface, and send them to the printer.

If there is any defect in the printing, the operator can request the reprinting of the defective slides.

When the production order is finalized through the ERP, an automation app eliminates the files, freeing up storage space.

Upon completion of the project, the processes of opening and closing production orders were fully automated, with the automation in image processing the heaviest functionalities of 3 employees were relieved, it allowed a 500% increase in production capacity, it was eliminated all file errors arriving at the printer and, even with image processing automation, there was a reduction in storage from 40TB to 8TB.