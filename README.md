# Model-for-Transfer-Learning
# 🦠 Covid-19 Detection using Transfer Learning (DenseNet121)

## 📌 Loyiha haqida

Ushbu loyiha **Deep Learning** va **Transfer Learning** texnologiyalaridan foydalanib **ko‘krak qafasi rentgen (Chest X-ray)** tasvirlari orqali **Covid-19 kasalligini aniqlash** uchun ishlab chiqilgan.

Model sifatida **DenseNet121 pretrained CNN arxitekturasi** ishlatildi va u yangi datasetga moslashtirildi.

Loyiha **Medical Image Classification** yo‘nalishida amaliy tajriba sifatida ishlab chiqilgan.

---

## 🎯 Loyiha maqsadi

Loyihaning asosiy maqsadi:

* 🧠 Transfer Learning texnologiyasini qo‘llash
* 🖼️ Medical tasvirlarni klassifikatsiya qilish
* 📊 Model aniqligini baholash
* 🔍 Prediction natijalarini vizual tahlil qilish
* 🚀 Real-world AI healthcare pipeline yaratish

---

## 📊 Dataset haqida

Dataset: **Covid-19 Radiography Dataset**

Dataset 3 ta sinfdan iborat:

* 🟢 Normal
* 🟡 Viral Pneumonia
* 🔴 Covid-19

Tasvir turi:

Chest X-ray Images

Dataset medical classification uchun maxsus tayyorlangan.

---

## 🧠 Ishlatilgan model

Model:

DenseNet121 (Pretrained on ImageNet)

Transfer Learning ishlatilish sabablari:

* Training vaqtini kamaytiradi ⚡
* Kam dataset bilan ham yaxshi ishlaydi 📉
* Feature extraction kuchli 📊
* Medical datasetlarda samarali ishlaydi 🔬

---

## ⚙️ Ishlatilgan texnologiyalar

Loyihada quyidagi texnologiyalar ishlatildi:

* 🐍 Python
* 🔥 PyTorch
* 🖼️ Torchvision
* 📊 Matplotlib
* 🔢 NumPy

---

## 🧪 Model Training Pipeline

Loyiha quyidagi bosqichlardan iborat:

### 1️⃣ Kutubxonalarni yuklash

Kerakli deep learning va visualization kutubxonalari import qilindi.

---

### 2️⃣ Dataset yuklash va transform qilish

Dataset quyidagi preprocessing bosqichlaridan o‘tkazildi:

* Resize
* Normalize
* Tensor formatga o‘tkazish

Dataset:

* Training set
* Test set

ga ajratildi.

---

### 3️⃣ Transfer Learning model qurish

DenseNet121 pretrained modeli yuklandi va oxirgi classifier layer datasetga moslashtirildi.

---

### 4️⃣ Model training

Training jarayonida:

* Loss function → CrossEntropyLoss
* Optimizer → Adam
* Epochlar orqali model o‘qitildi

Model har epoch davomida weightlarini yangiladi.

---

### 5️⃣ Test accuracy baholash

Model test dataset orqali baholandi.

Natijalar:

* Test accuracy hisoblandi
* Predictionlar tekshirildi
* Model samaradorligi analiz qilindi

---

### 6️⃣ Prediction visualization

Random test rasmlar orqali model predictionlari tekshirildi.

Visualization orqali:

* Real label
* Prediction label

solishtirildi.

---

## 📈 Natija

Model Covid-19 tasvirlarini muvaffaqiyatli klassifikatsiya qildi va medical dataset ustida samarali ishladi.

Transfer Learning yordamida training vaqti sezilarli darajada qisqardi va model aniqligi oshdi.

---

## 🚀 Kelajakdagi yaxshilanishlar

Kelajakda loyiha quyidagicha kengaytirilishi mumkin:

* 🔍 Grad-CAM visualization qo‘shish
* 📊 Confusion matrix qo‘shish
* 📈 ROC-AUC grafiklar chiqarish
* 🧠 EfficientNet modeli bilan solishtirish
* 🌐 Web deployment (Streamlit / Flask)

---

## 👨‍💻 Muallif

Jonibek Abdurahmonov

Machine Learning & Deep Learning enthusiast

Medical AI yo‘nalishida loyihalar ustida ishlamoqda 🚀
