# OpenCV: License plate recognition & Coin classification

> Procesamiento de Imágenes - TP 2  
> Tecnicatura Universitaria en Inteligencia Artificial (Universidad Nacional de Rosario)  
> Facundo Geuna, Pedro Casado, Máximo Alva  
> 2024

---

## 💰 Problema 1: Detección y clasificación de monedas y dados
* **Objetivo:** Segmentar automáticamente monedas y dados en una imagen, clasificarlos y calcular valores totales.
* **Implementación:**
  * Se transformó la imagen a espacio HSV.
  * Se umbralizó el canal *Hue* (Tono) para segmentar las monedas y el canal *Value* (Brillo) para aislar los dados.
  * Se clasificaron las monedas según su área ($1, $0.5, $0.1) sumando el dinero total.
  * Se aplicó un filtro `MedianBlur` sobre los recortes de los dados para limpiar ruido y se detectaron los contornos internos para contar el puntaje de la cara superior.
 
---

## 🚗 Problema 2: Detección de patentes de vehículos
* **Objetivo:** Elaborar un algoritmo capaz de detectar patentes automáticamente y segmentar sus caracteres individuales.
* **Implementación:**
  * Se convirtió la imagen a escala de grises y se binarizó.
  * Mediante el análisis de componentes conectadas (`cv2.connectedComponentsWithStats`), se aplicaron filtros sucesivos: primero por **área** (12 a 98 píxeles) y luego por **relación de aspecto** (alto/ancho entre 1 y 2.5) para aislar formas de caracteres.
  * Se identificaron conjuntos alineados analizando de a tres componentes (tríos) evaluando su alineación vertical y distancias horizontales.
  * Una vez localizada la patente, se segmentó cada carácter individualmente mediante *bounding boxes*.

---

## 💻 Stack tecnológico
* Python
* OpenCV
* NumPy
* Matplotlib

---

## 🚀 Cómo ejecutarlo
1. Cloná el repositorio.
	```bash
   git clone https://github.com/maximoalva/opencv-plate-recognition.git
   ```
2. Asegurate de tener instaladas las librerías necesarias:
   ```bash
   pip install opencv-contrib-python numpy matplotlib
   ```
3. ¡Ahora sí está todo listo para correr el código!
   ```bash
   python main.py
   ```
