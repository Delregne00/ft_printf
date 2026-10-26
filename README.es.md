# ft_printf

**Una reimplementación de la función printf de C, con mis propios gestores de conversión.**

[English](README.md) · [Català](README.ca.md) · **Español**

`Parte del Common Core de 42 Barcelona` · `Rango 1` · `C` · `Variadic functions`

---

## Descripción

`ft_printf` reproduce el comportamiento de `printf`: lee una cadena de formato, encuentra cada conversión `%` e imprime el argumento correspondiente. Devuelve el número de caracteres escritos, como el original.

## Qué enseña

- **Funciones variádicas** con `va_list`, `va_start`, `va_arg` y `va_end`.
- Convertir números a texto en base 10 y base 16.
- Imprimir direcciones de memoria (`%p`).
- Organizar un proyecto en módulos con una cabecera clara y una librería estática.

## Cómo funciona

El bucle principal recorre la cadena de formato carácter a carácter. Los caracteres normales se imprimen directamente. Cuando encuentra `%`, lee el carácter siguiente y llama al gestor de ese tipo, que devuelve cuántos caracteres ha impreso.

| Conversión | Imprime |
|:--:|:--|
| `%c` | un carácter |
| `%s` | una cadena |
| `%p` | la dirección de un puntero en hexadecimal |
| `%d` `%i` | un entero con signo |
| `%u` | un entero sin signo |
| `%x` `%X` | hexadecimal, en minúsculas o mayúsculas |
| `%%` | el signo de porcentaje |

## Compilar y ejecutar

```bash
git clone https://github.com/acarranz-dev/ft_printf.git
cd ft_printf
make            # builds libftprintf.a

cc main.c -L. -lftprintf -o program
```

## Estructura del proyecto

```
ft_printf/
├── includes/ft_printf.h
├── src/
│   ├── ft_printf.c          # reads the format string and dispatches each conversion
│   ├── conversions/         # one file per type: char, str, int, uint, hex, pointer, percent
│   └── utils/               # itoa, uitoa, putchar, putstr, strlen, strdup
└── Makefile
```

---

[Más proyectos en mi perfil](https://github.com/acarranz-dev)
