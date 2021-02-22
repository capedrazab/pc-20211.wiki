# Parallel Computing 
20211-1

[César Pedraza Bonilla](http://dis.unal.edu.co/~capedrazab/)

[enlace para ingresar a la clase]()

## Content

### Introducción

* Computación paralela. Generalidades [ppt](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/1_intro/introduccion_computacion_paralela.pptx)
* Modelos de paralelismo [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/1_intro/2-modelosParalelismo.pdf)
* Medición de rendimiento [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/1_intro/pc3-AnalisisRendimiento.pdf)
* Ley de Amdahl  
* Escalabilidad  

  Notebook de paralelización con hilos POSIX - pi [ipynb](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/2_omp/threads_posix.ipynb)  

### Paralelismo con arquitecturas de memoria compartida - OpenMP
* Generalidades  
* False sharing 
* Creación de hilos 
* Sincronización
* Anidamiento

  Diapositivas [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/2_omp/5-openMP.pdf)

  Notebook de paralelización con OpenMP - pi [ipynb](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/2_omp/openMP.ipynb)

  OpenMP Books [web](https://www.openmp.org/resources/openmp-books/)

  OpenMP Reference guides [web](https://www.openmp.org/resources/refguides/#)


### Paralelismo con arquitecturas de memoria compartida - CUDA
* Introducción
* Jerarquía de Hilos
* Jerarquía de memoria
* Sincronización
* Consideraciones para rendimiento

  CUDA programming guide [web](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html) - 
  Instalación de CUDA en Colab [web](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/cuda/CUDA_Colab_install)

    * CUDA occupancy calculator [xls](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/3_cuda/CUDA_Occupancy_Calculator.xls)
    * CUDA pi [src](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/3_cuda/pi.cu)

### Paralelismo con arquitecturas de memoria distribuida - MPI
* Clusters
* Generalidades
* Librería MPI
* Aplicaciones 

  mpi_test [src](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/4_mpi/mpi_test.c)	

  mpi_bcast [src](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/4_mpi/mpi_bcast-test.c)	

  mpi_gather [src](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/4_mpi/mpi_gather-test.c)	

  mpi_scatter [src](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/4_mpi/mpi_scatter-test.c)	

  Diapositivas [pdf](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/pc/4_mpi/6-MPI.pdf)
  
  Instrucciones para instalar openMPI [text](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/4_mpi/MPI_configurar-cluster-cloud.txt) 

## Bibliografía
* Programming massively parallel processos, Kirk David, Hwu Wen-Mei. Editorial Morgan Kaufmann. 2010.
* CUDA by example. Sanders Jason, Kandrot Edward. Editorial Addison Wesley. 2011.
* Parallel Programming. Rauber Thomas, Rnger Gudula. Editorial Springer. 2010.

## Otros
* Instrucciones para instalar kernel de c para jupyter [text](https://dis.unal.edu.co/~capedrazab/material_cursos/20211/jupyter_ckernel_docker_install) (previamente instalar jupyter)




## Prácticas

* Práctica 1 []()
* Práctica 2 []() 
* Práctica 3 

## Evaluación

* Parcial 1 30%
* Parcial 2 30%
* Prácticas 40%

