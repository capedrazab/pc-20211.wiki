# Parallel Computing 
2021-1

[César Pedraza Bonilla](http://dis.unal.edu.co/~capedrazab/)

[enlace para ingresar a la clase]()

## Content

### Introducción

* Computación paralela. Generalidades [ppt](https://github.com/capedrazab/pc-20211/blob/master/introduccion_computacion_paralela.pptx)
* Modelos de paralelismo [pdf](https://github.com/capedrazab/pc-20211/blob/master/2-modelosParalelismo.pdf)
* Medición de rendimiento [pdf](https://github.com/capedrazab/pc-20211/blob/master/3-AnalisisRendimiento.pdf)
* Ley de Amdahl  
* Escalabilidad  


### Paralelismo con arquitecturas de memoria compartida - OpenMP
* Generalidades  
* False sharing 
* Creación de hilos 
* Sincronización
* Anidamiento

  Diapositivas [pdf](https://github.com/capedrazab/pc-20211/blob/master/5-openMP.pdf)

  OpenMP Books [web](https://www.openmp.org/resources/openmp-books/)

  OpenMP Reference guides [web](https://www.openmp.org/resources/refguides/#)


### Paralelismo con arquitecturas de memoria compartida - CUDA
* Introducción
* Jerarquía de Hilos
* Jerarquía de memoria
* Sincronización
* Consideraciones para rendimiento

  CUDA programming guide [web](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html) - 
  Instalación de CUDA en Colab [web](https://github.com/capedrazab/pc-20211/blob/master/CUDA_Colab_install)

    * CUDA occupancy calculator [xls](https://github.com/capedrazab/pc-20211/blob/master/CUDA_Occupancy_Calculator.xls)
    * CUDA pi [src](https://github.com/capedrazab/pc-20211/blob/master/pi.cu)

### Paralelismo con arquitecturas de memoria distribuida - MPI
* Clusters
* Generalidades
* Librería MPI
* Aplicaciones 

  mpi_test [src](https://github.com/capedrazab/pc-20202/blob/master/mpi_test.c)	

  mpi_bcast [src](https://github.com/capedrazab/pc-20202/blob/master/mpi_bcast-test.c)	

  mpi_gather [src](https://github.com/capedrazab/pc-20202/blob/master/mpi_gather-test.c)	

  mpi_scatter [src](https://github.com/capedrazab/pc-20202/blob/master/mpi_scatter-test.c)	

  Diapositivas [pdf](https://github.com/capedrazab/pc-20202/blob/master/6-MPI.pdf)

## Bibliografía
* Programming massively parallel processos, Kirk David, Hwu Wen-Mei. Editorial Morgan Kaufmann. 2010.
* CUDA by example. Sanders Jason, Kandrot Edward. Editorial Addison Wesley. 2011.
* Parallel Programming. Rauber Thomas, Rnger Gudula. Editorial Springer. 2010.

## Otros
* Instrucciones para instalar kernel de c para jupyter [text](https://github.com/capedrazab/pc-20202/blob/master/jupyter_ckernel_docker_install) (previamente instalar jupyter)
* Notebook de paralelización con hilos POSIX - pi [ipynb](https://github.com/capedrazab/pc-20202/blob/master/threads_posix.ipynb)  
* Notebook de paralelización con OpenMP - pi [ipynb](https://github.com/capedrazab/pc-20202/blob/master/openMP.ipynb)
* Instrucciones para instalar openMPI [text](https://github.com/capedrazab/pc-20202/blob/master/MPI_configurar-cluster-cloud.txt) 

## Prácticas

* Práctica 1 []()
* Práctica 2 []() 
* Práctica 3 

## Evaluación

* Parcial 1 30%
* Parcial 2 30%
* Prácticas 40%

