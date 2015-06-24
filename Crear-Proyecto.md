Crear un proyecto asp Web vacío

Crear la carpeta `App_LocalResources`

Copiar el archivo `module.css` y vaciarlo.

Copiar el archivo `Module.build` y modificar la sección `<ModuleFolderName>`:

    <PropertyGroup>
      <WebsitePath>C:\websites\dnndev.me</WebsitePath>
      <WebsiteBinPath>$(WebsitePath)\bin</WebsiteBinPath>
      <ModuleFolderName>$(WebsitePath)\DesktopModules\Setim\SetimMod_|Tabla base|</ModuleFolderName>
    </PropertyGroup>

Descargar el proyecto ( `Unload Project` ) Editar el archivo del proyecto `SetimMod_Listas.csproj` y añadir al final:  

    <Import Project="Module.build" />

Volver a cargar el proyecto ( `Reload Project` )

Añadir las referencias a la capa ADL y a los dlls de DotNetNuke

    SetimADL
    SetimBasico
    DotNetNuke
    DotNetNuke.Web
    DotNetNuke.WebControls
    DotNetNuke.WebUtility
    Telerik.Web.UI
    Newtonsoft.Json