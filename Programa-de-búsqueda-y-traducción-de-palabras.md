Programa de búsqueda y traducción de palabras
Introducción
Este programa permite a los usuarios buscar y traducir palabras en diferentes idiomas utilizando un árbol AVL que contiene las palabras y sus traducciones correspondientes. Además, el programa guarda un historial de búsqueda para cada usuario, encripta las palabras buscadas y ofrece funcionalidades adicionales como guardar la palabra original y encriptada en archivos separados.

Requisitos del sistema
Sistema operativo: compatible con Windows, Linux o macOS.

Compilador de C++: Se requiere un compilador de C++ compatible con las bibliotecas estándar de C++.

Biblioteca estándar de C++: El programa utiliza las bibliotecas estándar de C++ para el manejo de archivos y operaciones básicas.

Árbol AVL: El programa utiliza un árbol AVL para almacenar y buscar palabras y sus traducciones.

Funcionamiento del programa
Carga del árbol AVL desde un archivo: El programa carga un árbol AVL previamente creado a partir de un archivo de texto.

Ingreso del nombre de usuario: El usuario ingresa su nombre de usuario.

Menú de opciones:

Buscar traducción de una palabra: El usuario puede ingresar una palabra y seleccionar el idioma al que desea traducirla. El programa buscará la traducción correspondiente en el árbol AVL y la mostrará. Además, guarda el historial de búsqueda del usuario, encripta la palabra buscada y guarda la palabra original y encriptada en archivos separados.

Salir: El usuario puede optar por salir del programa.

Guardado del historial de búsqueda: El programa guarda el historial de búsqueda del usuario en un archivo de texto, con el formato nombre_de_usuario_historial.txt.

Encriptación de palabras: El programa encripta las palabras buscadas según un conjunto de reglas predefinidas y guarda la palabra original y encriptada en archivos separados.

Guardado de archivos: El programa guarda la palabra original en un archivo llamado original.txt, la palabra encriptada en un archivo llamado encriptado.txt y la llave de encriptación en un archivo llamado llave.txt.

Funciones principales
loadAVLFromFile(const string& filename): Esta función carga un árbol AVL desde un archivo de texto que contiene las palabras y sus traducciones.

showMenu(AVLNode* root, string& username): Esta función muestra el menú de opciones al usuario y procesa su selección, permitiéndole buscar traducciones, guardar el historial de búsqueda y salir del programa.

searchTranslation(AVLNode* root, const std::string& word, const std::string& targetLanguage): Esta función busca la traducción de una palabra en el árbol AVL y la devuelve en el idioma deseado.

saveSearchEntry(const SearchEntry& entry, const std::string& filename): Esta función guarda una entrada de historial de búsqueda en un archivo de texto.

encryptWord(const std::string& word): Esta función encripta una palabra según un conjunto de reglas predefinidas.

saveWordToFile(const std::string& word, const std::string& filename): Esta función guarda una palabra en un archivo de texto.

Compilación y ejecución
El programa se compila utilizando un compilador de C++ compatible y se puede ejecutar simplemente escribiendo el nombre del ejecutable en la línea de comandos. Se recomienda compilar con el siguiente comando:



g++ -o programa programa.cpp
Donde programa.cpp es el nombre del archivo que contiene el código fuente del programa.

Limitaciones y consideraciones
El programa asume que el archivo que contiene el árbol AVL sigue un formato específico y contiene datos válidos.

La encriptación de palabras se realiza según un conjunto de reglas predefinidas y puede no ser segura en todos los casos.

El programa guarda archivos en el directorio de trabajo actual y no gestiona la ubicación de los archivos de manera dinámica.

Se espera que el usuario ingrese palabras y seleccione opciones válidas durante la interacción con el programa.
