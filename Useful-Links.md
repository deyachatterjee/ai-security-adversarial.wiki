* tensorflow/cleverhans
* bethgelab/foolbox
* IBM/adversarial-examples-toolbox
* baidu/AdvBox

1. Evasion attacks (What are they?) include DeepFool (Moosavi-Dezfooli et al., 2015)
Fast gradient method (Goodfellow et al., 2014)
Basic iterative method (Kurakin et al., 2016)
Projected gradient descent (Madry et al., 2017)
Jacobian saliency map (Papernot et al., 2016)
Universal perturbation (Moosavi-Dezfooli et al., 2016)
Virtual adversarial method (Miyato et al., 2015)
C&W L_2 and L_inf attacks (Carlini and Wagner, 2016)
NewtonFool (Jang et al., 2017)
Elastic net attack (Chen et al., 2017)
Spatial transformations attack (Engstrom et al., 2017)
Query-efficient black-box attack (Ilyas et al., 2017)
Zeroth-order optimization attack (Chen et al., 2017)
Decision-based attack (Brendel et al., 2018)
Adversarial patch (Brown et al., 2017)


2. Other defence methods include Feature squeezing (Xu et al., 2017)
Spatial smoothing (Xu et al., 2017)
Label smoothing (Warde-Farley and Goodfellow, 2016)
Adversarial training (Szegedy et al., 2013)
Virtual adversarial training (Miyato et al., 2015)
Gaussian data augmentation (Zantedeschi et al., 2017)
Thermometer encoding (Buckman et al., 2018)
Total variance minimization (Guo et al., 2018)
JPEG compression (Dziugaite et al., 2016)
PixelDefend (Song et al., 2017)

### Recent (popularity)
There's three related adversarial learning challenges in NIPS 2017. The first two focus on successfully generating adversarial images. The non-targeted challenge focuses on tricking the classifier with any other class, while the targeted challenge focuses on tricking the classifier into thinking the image is a specific target class. The third defense challenge focuses on training classifiers that are robust against adversarial attacks.

The defense challenge is scored based on how well the classifiers work in the face of adversarial attacks from the first two challenges, and the first two challenges are scored based on how well the adversarial attacks trick the classifiers in the third challenge.


