### Objetivo de la actividad

Desarrollar un programa en C usando OpenMP que realice el efecto espejo con 20 diferentes imagenes de más de 2000 pixeles por lado.

Como evidencia de la actividad deberá entregar un reporte en github que muestre los resultados obtenidos. Muestre como define la repartición de tareas entre los threads. Su programa debe usar siempre funciones (modular)

## Descripción del código
El código elaborado para esta práctica funciona mediante la paralelización a nivel de tareas (en donde se paralelizan 2 tareas, las cuales se explican en el código) para un mejor procesamiento, dicha paralelización fue elaborada con 1 solo thread, lo cual puede no parecer lo más óptimo, pero esta decisión se tomó con base en la calidad que se quiso conservar de la imagen, ya que si se aumentaba el número de threads esta podía llegar a tener una cantidad bastante alta de ruido, lo cual se traduce una pérdida del significado de la imagen original. Siguiendo con la descripción, posteriormente se logró aplicar los efectos deseados sobre cada una de las imágenes mediante el llamado de una función que realiza lo necesario, y para finalizar, mediante un arreglo que contiene los nombres de los archivos de las imágenes podemos acceder a cada uno de estos y aplicar la función que convierte a escala de grises, así como también a la función que hace el efecto de espejo a esta imagen transformada en escala de grises.

El código utilizado a continuación:

```c
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

void main_function(char arch[], char escala_grises[], char fliped[]){
    FILE *image, *outputImage_GrayScale, *outputImage_Flip_vertical, *outputImage_Flip_horizontal;
    image = fopen(arch, "rb"); // Imagen  gran formato (más de 2000 pixeles en ancho o alto) a transformar
    outputImage_GrayScale = fopen(escala_grises, "wb"); // Imagen transformada a escala de grises
    outputImage_Flip_vertical = fopen(fliped, "wb"); // Imagen transformada rotada verticalmente
    long ancho;
    long alto;
    unsigned char r, g, b; // Pixels
    unsigned char pixel;

    unsigned char cabecera[54];
    for (int i = 0; i < 54; i++)
    {
        cabecera[i] = fgetc(image);
        fputc(cabecera[i], outputImage_GrayScale); // Copia cabecera a nueva imagen
        fputc(cabecera[i], outputImage_Flip_vertical);
    }

    ancho = (long)cabecera[20] * 65536 + (long)cabecera[19] * 256 + (long)cabecera[18];
    alto = (long)cabecera[24] * 65536 + (long)cabecera[23] * 256 + (long)cabecera[22];
    printf("largo img %li\n", alto);//NOT OK
    printf("ancho img %li\n", ancho);//OK

    int alto_N = 3000;
    int ancho_N = ancho;
    long dimension_vector =  ancho_N * alto_N; //Cantidad total de pixeles RGB

    //Se reserva memoria considerando que cada pixel es RGB y ocupa 8 bits
    unsigned char* tmp_pixel_vector = malloc(((dimension_vector)*3)*sizeof (unsigned char));
    //Vector usado para guardar temporalmente el vector girado verticalmente
    unsigned char* tmp_flip_V_vector = malloc(((dimension_vector)*3)*sizeof (unsigned char)); //[0,255].

    if(tmp_pixel_vector == NULL || tmp_flip_V_vector == NULL )
    {
        printf("Error! Memory not allocated.");
        exit(0);
    }

    omp_set_num_threads(1);
    #pragma omp parallel
    {
        #pragma omp for schedule(dynamic)
        for (int i = 0; i < dimension_vector; i++)
        {
            // Debe ser ejecutado solo por un solo thread
            //#pragma omp region {} no fue utilizado ya que agrega mas ruido a la imagen
            #pragma omp critical
            b = fgetc(image);
            #pragma omp critical
            g = fgetc(image);
            #pragma omp critical
            r = fgetc(image);

            //Conversion a escala de Grises
            pixel = 0.21 * r + 0.72 * g + 0.07 * b;

            tmp_pixel_vector [i] = pixel;
            tmp_pixel_vector [i+1] = pixel;
            tmp_pixel_vector [i+2] = pixel;
        }

        // En las secciones siguientes de código de están paralelizando 2 operaciones,
        // Estas operaciones son las que transforman la imagen a escala de grises, y la
        // Segunda operación es la que aplica el efecto de espejo a la imagen transformada en escala de grises.

        //Imagen en escala de grises sin rotacion
        #pragma omp for schedule(dynamic)
        for (int i = 0; i < dimension_vector*3; i++)
        {
            fputc(tmp_pixel_vector[i], outputImage_GrayScale);
            fputc(tmp_pixel_vector[i+1], outputImage_GrayScale);
            fputc(tmp_pixel_vector[i+2], outputImage_GrayScale);
        }

        //Rotado verticalmente sobre su eje de simetría
        #pragma omp for schedule(dynamic)
        for (int i = 0; i < (alto_N); i++)
        {
            for (int j = 0; j < (ancho_N); j++)
            {
                tmp_flip_V_vector [j+(ancho_N*i)] = tmp_pixel_vector [(ancho_N-j)+(i*ancho_N)]; //*(i*ancho_N)
                tmp_flip_V_vector [(j+(ancho_N*i))+1]=  tmp_pixel_vector [((ancho_N-j)+(i*ancho_N))-1];
                tmp_flip_V_vector [(j+(ancho_N*i))+2]=  tmp_pixel_vector [((ancho_N-j)+(i*ancho_N))-2];

                fputc(tmp_flip_V_vector[j+(ancho_N*i)], outputImage_Flip_vertical);
                fputc(tmp_flip_V_vector[(j+(ancho_N*i))+1], outputImage_Flip_vertical);
                fputc(tmp_flip_V_vector[(j+(ancho_N*i))+2], outputImage_Flip_vertical);
            }
        }
    }

    free(tmp_pixel_vector);
    free(tmp_flip_V_vector);
    fclose(image);
    fclose(outputImage_GrayScale);
    fclose(outputImage_Flip_vertical);
}

int main() {
    char *archivos[20] = {"1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17" , "18","19", "20"};
    char ide[2880];
    char escala_gris[2880];
    char volteada[2880];
    int len = sizeof(archivos)/sizeof(char *);
    for(int i=0; i<len; i++){
        strcat(strcpy(ide, archivos[i]), ".bmp");
        strcat(strcpy(escala_gris, archivos[i]), "_gris_out.bmp"); ;
        strcat(strcpy(volteada, archivos[i]), "_flip_out.bmp"); ;
        main_function(ide, escala_gris, volteada);
    }
  return 0;
}
```
## Resultados obtenidos

Tal y como se puede observar en las capturas de pantalla de abajo, tenemos 20 imágenes originales de tamaño 2880*2880, y dichas imágenes a su vez tienen una versión en escala de grises y una versión con la misma escala de grises pero con el efecto de espejo, por lo cual podemos decir que el objetivo de la práctica fue logrado.

![primera_parte](https://user-images.githubusercontent.com/100893800/201078911-9e4a4845-2d5d-4ff5-b203-4abc63ecd9e4.png)

![Segunda parte](https://user-images.githubusercontent.com/100893800/201078952-91579a9f-4913-48aa-87d8-f2df79495fe3.png)

