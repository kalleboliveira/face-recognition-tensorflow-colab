# 🧠 Sistema de Reconhecimento Facial com TensorFlow

![Python](https://img.shields.io/badge/Python-3.10-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Colab](https://img.shields.io/badge/Google%20Colab-Enabled-yellow)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-Face%20Recognition-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

## 📌 Sobre o Projeto

Este projeto implementa um **sistema completo de detecção e reconhecimento facial**, desenvolvido como desafio prático do módulo de **Deep Learning / Visão Computacional da DIO**.

A solução utiliza:
- **Detecção facial pré-treinada**
- **Classificação facial com TensorFlow**
- **Transfer Learning**
- **Execução via Google Colab com webcam local**

O sistema é capaz de **detectar e reconhecer múltiplas faces simultaneamente**, exibindo bounding boxes e o nome da pessoa reconhecida.

---

## 🎯 Objetivos do Projeto

✔️ Utilizar uma rede treinada para **detecção facial**  
✔️ Utilizar uma rede neural para **reconhecimento/classificação facial**  
✔️ Aplicar **Transfer Learning com TensorFlow**  
✔️ Reconhecer **mais de uma face ao mesmo tempo**  
✔️ Executar o projeto no **Google Colab com webcam**  

---

## 🧠 Arquitetura da Solução

Webcam
↓
Detecção Facial (MTCNN)
↓
Recorte da Face
↓
Rede de Classificação (MobileNetV2 + TensorFlow)
↓
Exibição: Bounding Box + Nome

---

## ⚙️ Tecnologias Utilizadas

- Python 3.x  
- TensorFlow / Keras  
- MTCNN (Detecção Facial)  
- MobileNetV2 (Transfer Learning)  
- OpenCV  
- NumPy  
- Matplotlib  
- Google Colab  
- Git / GitHub  

---

## 📸 Dataset Facial

O dataset foi **criado manualmente** utilizando a webcam local via Google Colab.

Classes utilizadas:
- 👤 **Kalleb**
- 👤 **Jannaina**

Estrutura do dataset:

faces_dataset/
├─ Kalleb/
│ ├─ kalleb_0.jpg
│ ├─ kalleb_1.jpg
│
├─ Jannaina/
│ ├─ jannaina_0.jpg
│ ├─ jannaina_1.jpg


As imagens são capturadas, recortadas automaticamente com base na detecção facial e redimensionadas para o treinamento.

---

## 🧱 Modelo de Reconhecimento Facial

- Base: **MobileNetV2**
- Pesos pré-treinados: **ImageNet**
- Camadas convolucionais congeladas
- Classificador final treinado com faces capturadas

O modelo foi treinado utilizando **Transfer Learning**, garantindo rapidez no treinamento e boa generalização.

---

## 👁️ Detecção e Reconhecimento em Tempo Real

O sistema:
- Captura imagem da webcam
- Detecta múltiplas faces
- Classifica cada face individualmente
- Exibe bounding box + nome da pessoa

Resultado semelhante ao exemplo proposto no desafio da DIO.

---

## ✔️ Conclusão

Este projeto demonstra, na prática, a construção de um **sistema de reconhecimento facial do zero**, integrando detecção e classificação facial com TensorFlow.

Mesmo utilizando um dataset pequeno, foi possível:
✔️ Detectar múltiplas faces  
✔️ Reconhecer pessoas conhecidas  
✔️ Aplicar Transfer Learning  
✔️ Executar em ambiente cloud (Colab)  

---

## 🧑‍💻 Autor

**Denis Kalleb O. Costa**  
Projeto desenvolvido no contexto do Bootcamp DIO — Deep Learning & Visão Computacional.
