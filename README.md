# 🧪 Lab 1 – Image as a 2D Signal

**Curso:** Procesamiento Digital de Imágenes  
**Objetivo:** Comprender conceptos fundamentales del tratamiento digital de imágenes: cuantización, rango dinámico, histograma, contraste, corrección gamma y muestreo.

---

## 🔧 **0) Carga e inspección**
Se utiliza **peppers.png** (o **cameraman.tif** como alternativa).  
Luego se convierte a escala de grises y se muestra la información básica de la imagen.

**Resultados esperados:**
- Imagen RGB y en escala de grises.  
- Consola: tipo, rango y tamaño.

---

## 🎚️ **1) Cuantización y rango dinámico**

Se crean versiones de la imagen con diferente profundidad de bits:
- **8 bits** (original)
- **~6 bits**
- **~4 bits**

Código:
I6 = uint8(floor(double(I)/4)*4);
I4 = uint8(floor(double(I)/16)*16);

yaml
Copiar código

**Observaciones:**
- A menor número de bits, aparecen **bandas de color** y **pérdida de detalle** (posterización).  
- La transición de tonos se vuelve menos suave.

---

## 📊 **2) Histograma y estiramiento de contraste**

Se normaliza la imagen y luego se aplica **contrast stretching**:

I_norm = mat2gray(I);
I_stretch = imadjust(I,[0.2 0.8],[0 1]);

yaml
Copiar código

**Efecto:**
- El histograma se expande hacia todo el rango de intensidades.  
- Mejora la visibilidad de regiones oscuras o claras.  
- Es un proceso **lineal**.

---

## ⚙️ **3) Corrección gamma**

Se aplica una corrección **no lineal**:

I_gamma_low = imadjust(I,[],[],0.6); % aclara
I_gamma_high = imadjust(I,[],[],1.6); % oscurece

yaml
Copiar código

**Efecto:**
- **γ < 1** → aclara los tonos medios.  
- **γ > 1** → oscurece la imagen.  
- A diferencia del contraste lineal, gamma modifica la luminancia **de forma no uniforme**.

---

## 🔍 **4) Muestreo y aliasing**

Se reduce la imagen al 10% y luego se amplía nuevamente:

scale = 0.1;
I_small = imresize(I, scale, 'nearest');
I_back = imresize(I_small, size(I), 'nearest');

markdown
Copiar código

**Efecto:**
- Se pierden los detalles finos (**frecuencias altas**).  
- Al reescalar aparecen **artefactos de aliasing**: bordes dentados y patrones falsos.  
- Relacionado con el **teorema de Nyquist** (submuestreo genera ambigüedad).
