# 🧮 Actividad 1 – Algoritmos en Dart

## 📝 Descripción
Seis programas de consola escritos en **Dart**. Cada uno define una clase para su lógica, usa la librería `dart:io` para leer datos del usuario y valida las entradas (campos vacíos, valores no numéricos o fuera de rango).

| # | Archivo | Algoritmo | Fórmula |
|---|---------|-----------|---------|
| 0 | `bin/mayor_edad.dart` | Ejercicio de entrenamiento: mayor o menor de edad | `edad >= 18` |
| 1 | `bin/distancia_mru.dart` | Distancia recorrida en MRU | `D = V * T` |
| 2 | `bin/planilla_empleado.dart` | Planilla mensual de un empleado | `total = horas * tarifa` |
| 3 | `bin/hipotenusa.dart` | Hipotenusa de un triángulo rectángulo (`dart:math`) | `H = √(a² + b²)` |
| 4 | `bin/celsius_fahrenheit.dart` | Temperatura del horno de °C a °F | `F = (C * 1.8) + 32` |
| 5 | `bin/serie_fibonacci.dart` | Serie 1 1 2 3 5 8 13… hasta 100 | `t(n) = t(n-1) + t(n-2)` |

## 🎯 Buenas prácticas aplicadas
- **Nomenclatura:** clases en `PascalCase` (`TrianguloRectangulo`), variables y funciones en `camelCase` (`calcularHipotenusa`), archivos en `snake_case`.
- **POO:** cada problema se modela con una clase y un método que hace el cálculo.
- **Validaciones:** ningún dato puede quedar vacío y los números se revisan con `tryParse`.

## 🚀 Cómo ejecutar
Requisito: [Dart SDK](https://dart.dev/get-dart) 3.5 o superior.

```bash
dart pub get
dart run bin/mayor_edad.dart
dart run bin/distancia_mru.dart
dart run bin/planilla_empleado.dart
dart run bin/hipotenusa.dart
dart run bin/celsius_fahrenheit.dart
dart run bin/serie_fibonacci.dart
```

## 👤 Autor
| Aprendiz | GitHub | Actividades |
| :--- | :--- | :--- |
| **Jose Fernando Morales** | [@progradorpro](https://github.com/progradorpro) | Desarrollo de los 6 algoritmos y documentación |

Programa: Análisis y Desarrollo de Software (ADSO) – SENA, Ficha 3312824.
