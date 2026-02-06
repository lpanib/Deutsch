# Instrucciones para usar la aplicación web

## 🚀 Cómo abrir la aplicación

### Opción 1: Servidor local (Recomendado)

Para evitar problemas de CORS del navegador, es mejor usar un servidor local:

#### Con Python:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Luego abre en tu navegador: `http://localhost:8000`

#### Con Node.js (si tienes http-server instalado):
```bash
npx http-server -p 8000
```

#### Con PHP:
```bash
php -S localhost:8000
```

### Opción 2: Abrir directamente

Puedes abrir `index.html` directamente en tu navegador haciendo doble clic, pero algunos navegadores pueden bloquear la carga de archivos JSON por seguridad (política CORS).

## 📁 Estructura de archivos

```
aleman-a1/
├── index.html                          # Archivo principal de la aplicación
├── README.md                           # Documentación del proyecto
├── INSTRUCCIONES.md                    # Este archivo
├── indice-unidades.json                # Índice de unidades
└── unidad-1/
    ├── tema-1-presentaciones-saludos.json
    ├── tema-2-alfabeto-pronunciacion.json
    ├── tema-3-numeros-0-20.json
    ├── tema-4-verbo-sein.json
    └── tema-5-articulos-definidos-indefinidos.json
```

## 🎯 Cómo usar la aplicación

1. **Navegación**: Usa los botones en la parte superior para cambiar entre temas
2. **Explicación**: Lee la sección de explicación para entender el contenido
3. **Ejercicios**: Responde los ejercicios interactivos
4. **Corrección**: Después de responder, verás la corrección automáticamente
5. **Puntuación**: Tu puntuación se actualiza en tiempo real

## ✨ Características

- ✅ Diseño responsive (funciona en móvil y escritorio)
- ✅ Ejercicios interactivos con feedback inmediato
- ✅ Sistema de puntuación estilo Duolingo
- ✅ Corrección detallada con explicaciones
- ✅ Identificación de errores típicos de hispanohablantes

## 🔧 Solución de problemas

### Error: "Failed to fetch" o problemas de CORS

**Solución**: Usa un servidor local (ver Opción 1 arriba)

### Los ejercicios no se muestran correctamente

**Solución**: 
1. Verifica que todos los archivos JSON estén en la carpeta correcta
2. Abre la consola del navegador (F12) para ver errores específicos
3. Asegúrate de usar un servidor local

### El contenido no se carga

**Solución**:
1. Verifica que la estructura de carpetas sea correcta
2. Asegúrate de que los nombres de archivos coincidan exactamente
3. Comprueba que los archivos JSON sean válidos

## 📝 Notas

- La aplicación funciona completamente offline una vez cargada
- Todos los datos están en archivos JSON locales
- No se requiere conexión a internet después de la carga inicial
- Compatible con Chrome, Firefox, Safari y Edge (versiones recientes)

## 🎓 Contenido

El contenido sigue estrictamente:
- Currículo de la Escuela Oficial de Idiomas (EOI)
- Libro "Momente A1"
- Nivel A1 del Marco Común Europeo de Referencia

¡Disfruta aprendiendo alemán! 🇩🇪

