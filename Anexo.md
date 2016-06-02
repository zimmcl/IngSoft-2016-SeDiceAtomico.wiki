|Contenido|
|:--|
|Formularios|

###Formularios
---

<H4 align=left>Solicitud de cambio</H4>
> 
>#####Proyecto: Simulador cinta de correr                   

>**Nombre:** Zimmel, Ezequiel
 
>**Severidad: Mayor**

>**Fecha**: 10/04/2016

>--

>#### Descripción detallada del fallo:
>En la operación de división cuando se ingresan 2 números negativos el resultado da negativo. Cuando el segundo operando >es negativo, la operación suele dar valores de salida erróneos.

>--
>####  Forma de reproducirlo:
>Probar la calculador en la operación de división. Versión 2.0.0, Versión 2.1.0.

>--
>####  Segmento de código (opcional):

>```javascript
strToken=JOptionPane.showInputDialog(null,"INGRESE LA OPERACION: ","Ingrese la Operacion");	
		/*-VERIFICO OPERADOR "-" EN EL INICIO DE LA OPERACION.
		   ALMACENO ELEMENTOS EN ARREGLO EXTRAIDOS DE LA CADENA "STRTOKEN"-*/
		for(int i=0;i<strToken.length();i++)
		{
			if(strToken.charAt(i)=='-')
			{	
				arreglo.add("-1");
				i++;
			}else{
			arreglo.add(Character.toString(strToken.charAt(i)));}
		}
		arreglo.add("Fin");
		if(arreglo.contains("+")||arreglo.contains("*")||arreglo.contains("%")||arreglo.contains("-"))
		{
			JOptionPane.showMessageDialog(null,"Error en el operador");
			Calculadora.Menu();
			System.exit(0);
		}
```

---
`                   

<!---
@huboard:{"order":3.0,"milestone_order":3,"custom_state":""}
-->