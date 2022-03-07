justificación- juan Andres Ferrer.

en la primera sección de código ( **void getArray(struct array *parr)*** ) .

tiene dos entradas char de 30 espacios cada uno, después de nombrarlas toma los datos en el sistema. 

después se convierte en variables tipo int almacenándolos en un arreglo temporal

con el ciclo for se ingresan los datos que conforman el arreglo hasta tener la  misma cantidad del anterior.
 
////////////////////////////////////////////////////////////////////////////////


en la seguanda sección de código ( **void arrayCommon(struct array *arrIn1, struct array *arrIn2, struct array *arrOut)***** ) .


creamos un espacio para el arreglo de salida con un espacio a las variables char.

para encontrar los elementos en común se compara con ciclos for imitando un bubble shot revisando cada dato en cada posición

si los dos datos son iguales en entra aun ciclo for donde si son iguales los almacena pero si son repetidos a uno ya visto no volverá a contarse gracias a la variable **bool**.


esto se guarda en el arreglo de salida y gracias a la variable **posi** se determina el tamaño.       


   