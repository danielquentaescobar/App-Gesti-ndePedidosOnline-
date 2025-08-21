# 🛒 Tienda Online - CRUD con Flutter y Firebase

Una aplicación completa de tienda online desarrollada en Flutter con Firebase como backend. Incluye un sistema CRUD completo para la gestión de productos, carrito de compras, historial de pedidos y panel de administración.

![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/firebase-%23039BE5.svg?style=for-the-badge&logo=firebase)
![Dart](https://img.shields.io/badge/dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white)

## 🚀 Características Principales

### 🛍️ **Para Clientes**
- **Catálogo de Productos**: Visualización de productos con imágenes, precios y stock
- **Carrito de Compras**: Agregar, modificar cantidades y eliminar productos
- **Gestión de Pedidos**: Realizar pedidos y ver el historial completo
- **Interfaz Responsive**: Diseño adaptable para diferentes dispositivos

### 👨‍💼 **Para Administradores**
- **CRUD Completo de Productos**: Crear, leer, actualizar y eliminar productos
- **Gestión de Inventario**: Control de stock y categorías
- **Panel de Administración**: Interfaz dedicada para gestión de productos
- **Validaciones**: Formularios con validaciones en tiempo real

### 🔧 **Características Técnicas**
- **Firebase Firestore**: Base de datos en tiempo real
- **State Management**: Provider para gestión de estado
- **Arquitectura Limpia**: Separación de responsabilidades
- **Responsive Design**: Adaptable a móvil, tablet y escritorio

## 📱 Capturas de Pantalla

### Catálogo de Productos
- Vista de grid con productos
- Información de precio y stock
- Botones para agregar al carrito

### Panel de Administración
- Lista de productos administrables
- Formularios para crear/editar productos
- Confirmaciones de eliminación

### Carrito y Pedidos
- Gestión de cantidades
- Cálculo de totales
- Historial de pedidos realizados

## 🛠️ Instalación y Configuración

### Prerrequisitos

Antes de comenzar, asegúrate de tener instalado:

- **Flutter SDK** (3.9.0 o superior)
- **Dart SDK** (incluido con Flutter)
- **Android Studio** o **VS Code** con extensiones de Flutter
- **Git** para clonar el repositorio
- **Cuenta de Firebase** (gratuita)

### 🔧 Verificar Instalación de Flutter

```bash
flutter doctor
```

### 📥 Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/tienda_online.git](https://github.com/danielquentaescobar/App-Gesti-ndePedidosOnline-
cd tienda_online
```

### 🔥 Configuración de Firebase

#### 1. Crear Proyecto en Firebase
1. Ve a [Firebase Console](https://console.firebase.google.com/)
2. Crea un nuevo proyecto llamado "tienda-online"
3. Habilita **Firestore Database** en modo de prueba

#### 2. Instalar Firebase CLI
```bash
npm install -g firebase-tools
```

#### 3. Inicializar Firebase en el Proyecto
```bash
# Instalar FlutterFire CLI
dart pub global activate flutterfire_cli

# Configurar Firebase (esto genera firebase_options.dart)
flutterfire configure
```

#### 4. Configurar Firestore
En Firebase Console:
1. Ve a **Firestore Database**
2. Crea las siguientes colecciones:
   - `productos` (para almacenar productos)
   - `pedidos` (para almacenar pedidos)

### 📦 Instalar Dependencias

```bash
flutter pub get
```

### ▶️ Ejecutar la Aplicación

#### Para Desarrollo Web:
```bash
flutter run -d chrome
```

#### Para Android:
```bash
# Asegúrate de tener un dispositivo conectado o emulador ejecutándose
flutter devices
flutter run
```

#### Para iOS:
```bash
flutter run -d ios
```

#### Para Windows:
```bash
flutter run -d windows
```

## 📂 Estructura del Proyecto

```
lib/
├── main.dart                 # Punto de entrada de la aplicación
├── firebase_options.dart     # Configuración de Firebase (generado)
│
├── models/                   # Modelos de datos
│   ├── producto.dart
│   ├── item_carrito.dart
│   └── pedido.dart
│
├── services/                 # Servicios de Firebase
│   └── producto_service.dart
│
├── providers/                # Gestión de estado
│   └── cart_provider.dart
│
├── screens/                  # Pantallas de la aplicación
│   ├── main_screen.dart
│   ├── catalogo_screen.dart
│   ├── carrito_screen.dart
│   ├── historial_screen.dart
│   ├── admin_screen.dart
│   └── formulario_producto_screen.dart
│
└── widgets/                  # Widgets reutilizables
    ├── producto_card.dart
    └── carrito_item.dart
```

## 🎯 Uso de la Aplicación

### 👥 **Para Usuarios (Clientes)**

1. **Explorar Productos**:
   - Abre la app en la pestaña "Catálogo"
   - Navega por los productos disponibles
   - Ve precios, stock y descripciones

2. **Agregar al Carrito**:
   - Presiona "Añadir" en cualquier producto
   - Ve a la pestaña "Carrito" para revisar

3. **Gestionar Carrito**:
   - Modifica cantidades con los botones +/-
   - Ve el total calculado automáticamente
   - Presiona "REALIZAR PEDIDO" para finalizar

4. **Ver Historial**:
   - Ve a "Mis Pedidos" para ver pedidos anteriores
   - Expande cada pedido para ver detalles

### 👨‍💼 **Para Administradores**

1. **Acceder al Panel Admin**:
   - Ve a la pestaña "Admin" en la navegación

2. **Crear Productos**:
   - Presiona el botón flotante "Nuevo Producto"
   - Llena todos los campos obligatorios (*)
   - Agrega URL de imagen (opcional)
   - Selecciona una categoría
   - Presiona "Crear"

3. **Editar Productos**:
   - En la lista de productos, presiona el ícono ✏️ azul
   - Modifica los campos necesarios
   - Presiona "Actualizar"

4. **Eliminar Productos**:
   - Presiona el ícono 🗑️ rojo
   - Confirma la eliminación en el diálogo

## 🔥 Configuración de Firebase

### Reglas de Firestore

Para desarrollo, configura las siguientes reglas en Firestore:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Permitir lectura y escritura para desarrollo
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

**⚠️ IMPORTANTE**: Estas reglas son para desarrollo. Para producción, implementa reglas de seguridad adecuadas.

### Estructura de Datos en Firestore

#### Colección `productos`:
```json
{
  "nombre": "Producto Ejemplo",
  "descripcion": "Descripción del producto",
  "precio": 99.99,
  "stock": 10,
  "imagen": "https://ejemplo.com/imagen.jpg",
  "categoria": "Electrónicos"
}
```

#### Colección `pedidos`:
```json
{
  "items": [
    {
      "productoId": "id_del_producto",
      "nombre": "Producto",
      "cantidad": 2,
      "precio": 99.99
    }
  ],
  "total": 199.98,
  "estado": "Pendiente",
  "fecha": "timestamp"
}
```

## 📦 Dependencias Principales

Las dependencias se instalan automáticamente con `flutter pub get`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^2.15.1      # Core de Firebase
  cloud_firestore: ^4.9.1     # Base de datos Firestore
  provider: ^6.0.5            # Gestión de estado
  cupertino_icons: ^1.0.8     # Iconos iOS
```

## 🚀 Comandos Útiles

### Desarrollo
```bash
# Obtener dependencias
flutter pub get

# Ejecutar en modo debug
flutter run

# Ejecutar en web
flutter run -d chrome

# Hot reload (durante desarrollo)
# Presiona 'r' en la terminal

# Hot restart
# Presiona 'R' en la terminal
```

### Compilación
```bash
# Compilar para Android (APK)
flutter build apk

# Compilar para Android (App Bundle)
flutter build appbundle

# Compilar para Web
flutter build web

# Compilar para Windows
flutter build windows
```

### Análisis y Calidad
```bash
# Analizar código
flutter analyze

# Formatear código
flutter format .

# Ejecutar tests
flutter test
```

## 🔧 Solución de Problemas Comunes

### Error: "Unable to locate Android SDK"
```bash
# Instalar Android Studio y configurar SDK
# O configurar manualmente:
flutter config --android-sdk /path/to/android/sdk
```

### Error: Firebase no configurado
```bash
# Reconfigurar Firebase
flutterfire configure
```

### Error de dependencias
```bash
# Limpiar y reinstalar dependencias
flutter clean
flutter pub get
```

### Error de compilación web
```bash
# Compilar específicamente para web
flutter build web --web-renderer canvaskit
```

## 🌟 Funcionalidades Adicionales Sugeridas

### Para expandir la aplicación:

- **🔐 Autenticación**: Login/registro de usuarios
- **💳 Pagos**: Integración con pasarelas de pago
- **📧 Notificaciones**: Push notifications para pedidos
- **🔍 Búsqueda**: Filtros y búsqueda de productos
- **⭐ Reviews**: Sistema de calificaciones
- **📊 Analytics**: Dashboard con estadísticas
- **🚚 Envíos**: Seguimiento de pedidos
- **💰 Descuentos**: Sistema de cupones

## 📝 Notas de Desarrollo

- La aplicación usa **Provider** para gestión de estado simple
- **StreamBuilder** proporciona actualizaciones en tiempo real
- Las imágenes se manejan por URL (considera usar Firebase Storage)
- Validaciones están implementadas en los formularios
- El diseño es responsive y funciona en múltiples plataformas

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/nueva-caracteristica`)
3. Commit tus cambios (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/nueva-caracteristica`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

**Tu Nombre**
- GitHub: [@tu-usuario](https://github.com/tu-usuario)
- Email: tu-email@ejemplo.com

## 🆘 Soporte

Si tienes problemas o preguntas:
1. Revisa la sección de **Solución de Problemas**
2. Busca en [Issues existentes](https://github.com/tu-usuario/tienda_online/issues)
3. Crea un nuevo issue con detalles del problema

---

⭐ **¡Si te gusta este proyecto, dale una estrella!** ⭐
