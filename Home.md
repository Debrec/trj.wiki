#TRJ

Un modelo para el cálculo de trayectorias de parcelas de aire en la estratósfera. Calcula las trayectorias bidimensionales de parcelas de aire sobre superficies de temperatura potencial constante. El transporte vertical se modela por la interpolación de las superficies de temperatura potencial constante.

Se utiliza como fuente datos de vientos, temperatura y presión del centro europeo de predicción del clima ECMWF, el modelo lee los archivos del centro europeo directamente de su formato netcdf.

Existe una interface 3d para la tropósfera pero falta testearla.

Es requisito para compilar el modelo contar con las cabeceras y librerías de netcdf en su versión 3 para fortran 90. El modelo puede ser compilado con gfortran y posiblemente realizando algunas modificaciones pueda compilarse con algún otro compilador de fortran 95.