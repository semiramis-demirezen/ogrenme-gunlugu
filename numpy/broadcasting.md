# NumPy Broadcasting ve Yapay Zekada Kullanımı

## Nerede karşılaştım?

Yapay zeka alanında kendimi geliştirmek için Python kütüphanelerini araştırırken NumPy Broadcasting ile karşılaştım. Yapay zeka modellerinde veriler üzerinde nasıl matematiksel işlem yapıldığını öğrenmek için bu konuyu araştırdım.

## Ne öğrendim?

Broadcasting, NumPy'da farklı şekillerdeki uyumlu diziler arasında işlem yapmamızı sağlar. Böylece her eleman için ayrı ayrı döngü yazmamız gerekmez.

Broadcasting kuralları:

- Boyutlar sağdan sola karşılaştırılır.
- Boyutlar eşit olmalı veya biri 1 olmalıdır.
- Eksik boyutlar 1 kabul edilir.
- Boyutlar uyumlu değilse hata alınır.

Bu yöntem yapay sinir ağlarında, görüntü işlemede ve yapay zeka modellerine veri hazırlamada kullanılabilir.

## Örnek

### 1. Yapay sinir ağlarında bias ekleme

```python
import numpy as np

outputs = np.array([[2, 4], [6, 8]])
bias = np.array([1, 2])

# her noronun cikisina kendi bias degerini ekliyoruz
print(outputs + bias)
```

Çıktı:

```
[[ 3  6]
 [ 7 10]]
```

Broadcasting sayesinde aynı bias değerleri her veri örneğine uygulanır.

### 2. Görüntü işlemede piksel normalizasyonu

```python
import numpy as np

image = np.array([[0, 255], [255, 0]])

# piksel degerlerini 0 ile 1 arasina getiriyoruz
print(image / 255)
```

Çıktı:

```
[[0. 1.]
 [1. 0.]]
```

Bu işlem görüntüleri bazı yapay zeka modellerinin kullanabileceği ölçeğe getirmek için yapılır.

### 3. Makine öğrenmesinde veri standardizasyonu

```python
import numpy as np

data = np.array([[10, 100], [20, 200], [30, 300]])

# her sutunun ortalamasini ve standart sapmasini buluyoruz
mean = data.mean(axis=0)
std = data.std(axis=0)

# verileri standardize ediyoruz
print(np.round((data - mean) / std, 2))
```

Çıktı:

```
[[-1.22 -1.22]
 [ 0.    0.  ]
 [ 1.22  1.22]]
```

Broadcasting sayesinde her sütuna kendi ortalaması ve standart sapması uygulanır. Böylece farklı ölçeklerdeki veriler ortak bir ölçeğe getirilir.

## Kaynak

[NumPy Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html)
