# Educacion-en-mujeres
Este proyecto final muestra el nivel de escolaridad en las mujeres y en de que municipio son. Fueron 50 mujeres encuestadas, cada una abarca entre los 20 y 50 años, los municipios principales son Silao, Leon y Guanajuato. Dicho esto, en este trabajo se mostrara si hay una relación (significancia) y tambien una grafica de barras.

## Ejecucion de formulas 

list.files()
library(readxl)
datos<-read_excel("base_datos_mujeres_educacion.xlsx")
View(datos)
summary(datos)
tab <- table(datos$Edad, datos$`Nivel de escolaridad`)
tab
chisq.test(tab)
prop_fila <- prop.table(tab, 1) * 100
prop_fila_df <- as.data.frame.matrix(round(prop_fila, 1))
prop_fila_df
prop_col <- prop.table(tab, 2) * 100
prop_col_df <- as.data.frame.matrix(round(prop_col, 1))
prop_col_df

## grafica de barras

install.packages("ggplot2")
library(ggplot2)
df_barras <- data.frame( educacion = c("Escuela", "Secundaria", "Prepa", "Licenciatura"), personas = c(10, 12 ,15,13 ) )
print(df_barras)
instalar.paquetes("ggplot2")
library(ggplot2)
ggplot(df_barras, aes(x = educacion, y = personas))+ geom_col(aes(fill = educacion))+ labs( title = "Nivel de escolaridad de mujeres", x = "Educacion", y = "Número de personas" ) + theme_minimal()

# Resultados
<img width="520" height="141" alt="image" src="https://github.com/user-attachments/assets/01b19d8f-71cf-43d3-aa0b-2580173abe3f" />
<img width="322" height="385" alt="image" src="https://github.com/user-attachments/assets/93fc59e3-9bde-4981-8d1f-1babe6872f86" />
<img width="447" height="425" alt="image" src="https://github.com/user-attachments/assets/08323b12-7c3a-4255-a733-232572941506" />
<img width="200" height="95" alt="image" src="https://github.com/user-attachments/assets/93c5f3e9-671f-4661-9093-51a1ee42b324" />
<img width="652" height="531" alt="image" src="https://github.com/user-attachments/assets/4ae2b764-0530-43f2-b686-d66b5c5dedef" />

# Bases
[base_datos_mujeres_educacion.xlsx](https://github.com/user-attachments/files/27658677/base_datos_mujeres_educacion.xlsx)


[Grafica de barras proyec final.pdf](https://github.com/user-attachments/files/27658713/Grafica.de.barras.proyec.final.pdf)

# Conclusiones 
Se realizó una prueba Chi-cuadrada de Pearson para analizar la relación entre las variables. El resultado obtenido no mostró una relación estadísticamente significativa (p=0.5889). Sin embargo, R emitió una advertencia indicando que la aproximación Chi-cuadrada podría ser incorrecta, probablemente debido al tamaño reducido de la muestra o a frecuencias esperadas bajas en algunas categorías. La prueba Chi-cuadrada indicó que no existe una asociación significativa entre las variables analizadas.
#### Una distribución de personas según nivel educativo y el resultado de una prueba Chi-cuadrada utilizada para analizar si existe relación entre variables categóricas. El análisis no encontró una relación estadísticamente significativa, ya que el valor p fue mayor a 0.05.




