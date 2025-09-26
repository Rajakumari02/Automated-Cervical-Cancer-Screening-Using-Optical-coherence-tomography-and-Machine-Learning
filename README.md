# Automated-Cervical-Cancer-Screening-Using-Optical-coherence-tomography-and-Machine-Learning

-->Developed a  computer-aided diagnosis (CADx) system specifically for classifying  cervical Optical Coherence Tomography (OCT) images. The focus is on leveraging a contrastive self-supervised learning (SSL) strategy to utilize texture features from unlabeled OCT images. 
-->Designed to address the challenge of limited labeled datasets, enhancing both the accuracy and efficiency of cervical cancer screening.
-->Improved diagnostic precision and reduce the need for extensive labeled data. This method enables the extraction of meaningful features from OCT images contribute to more accurate classification and interpretation.
-->Proposed CADx approach assist medical professionals by providing better interpretability and supporting early detection and treatment of high-risk cervical lesions. This advancement has the potential to enhance patient outcomes and streamline the screening process for cervical cancer

Process Flow:

<img width="410" height="120" alt="image" src="https://github.com/user-attachments/assets/9bd92340-9dd2-4078-9e1b-c79c650fc92f" />

Sample Output:

<img width="410" height="120" alt="image" src="https://github.com/user-attachments/assets/6dbd5cd7-3e2c-490f-a325-3639eb01e0e6" />

#Final Ouput Sample: Cancerous or Non-Cancerous

<img width="410" height="120" alt="image" src="https://github.com/user-attachments/assets/59b00b60-5690-4b0d-b2b3-591531c9852f" />

#HOG Features Sample :

<img width="410" height="120" alt="image" src="https://github.com/user-attachments/assets/2a97488f-5c6f-49c8-ae45-1c444a3d6a33" />

Conclusion:

The project presents a new methodology for cervical cancer screening based on the integration of OCT images, FDTD simulations, and machine learning. This system classifies the cervical tissues as either cancerous or non-cancerous by using Tiny3Dbased FDTD simulations of the cervical tissues and then applying the machine-learning algorithms to extract features from the OCT images. By combining synthetic OCT images generated from FDTD simulations with real OCT images, the accuracy of the machine learning model has been increased by expanding the dataset and allowing for better generalization of the model. The implementation of Histogram of Oriented Gradients (HOG) features resulted in further improvement of classification performance based on essential texture-related information to differentiate between cancerous and non-cancerous tissues. 

The model performed well and classified OCT images strongly, and incorporation into a real-time system could help improve diagnostic workflows significantly by returning rapid accurate screening results. This project is one step forward toward more accurate and non-invasive cervical cancer screening methods, with the potential for wider application in clinical settings, where early detection is crucial for improving patient outcomes.
