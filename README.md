# 🌰 Pistachio Image Generation using GANs

This project applies a **Generative Adversarial Network (GAN)** to generate synthetic images of pistachios.  
It demonstrates the use of adversarial training for creating realistic agricultural imagery.

---

## ⚙️ Project Workflow

1. **Data Preparation**  
   - Loaded the Pistachio image dataset.  
   - Resized and normalized images for GAN training.  
   - Created batches of training data.  

2. **Modeling (GAN)**  
   - **Generator**: learns to create synthetic pistachio images from random noise.  
   - **Discriminator**: learns to distinguish between real pistachio images and generated ones.  
   - Trained both models in an adversarial setup.  

3. **Training**  
   - Iteratively updated generator and discriminator.  
   - Visualized generated samples at different epochs.  
   - Monitored generator and discriminator losses.  

4. **Evaluation**  
   - Compared real vs generated pistachio images.  
   - Assessed visual quality and diversity of generated samples.  
   - Generated a gallery of synthetic pistachios.  

---

## 📈 Results and Conclusion

- The GAN successfully generated **realistic pistachio images** after sufficient training epochs.  
- Image sharpness and diversity improved gradually across training.  
- The approach can be used for **data augmentation** in pistachio classification tasks or other agricultural image datasets.
