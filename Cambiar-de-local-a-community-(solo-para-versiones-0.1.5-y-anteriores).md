**_OJO: Deberás seguir estos pasos SOLO si has descargado una versión 0.1.5 o anterior_**

Con el afán de que el módulo llegue a la gran mayoría de gente que lo necesite hemos pensado que también debería estar en Magento Connect (lo estará muy pronto), lo que nos obliga a hacer unas sencillas modificaciones que os vamos a explicar a continuación:

1. Localizamos la carpeta **Devopensource** que se encuentra en **app/code/local.**            
[[images/appCodeLocal.png]]
 
2. Esta carpeta **Devopensource** la movemos a **app/code/community** y la borramos de su anterior localización (**app/code/local**).                                                    
[[images/community.png]]

3. Navegamos hastas **app/etc/modules** y localizamos el fichero **Devopensource_Redsys.xml**, lo abrimos y donde pone **local** ahora lo cambiamos por **community**.                  
[[images/moduleCommunity.png]]

