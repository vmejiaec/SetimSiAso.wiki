Descargar la librería desde 

http://www.decorplanit.com/plugin/

Guardar la librería en el directorio del DNN

`C:\websites\dnndev.me\Resources\Shared\scripts`

Desde el control ascx se debe agregar la librería al inicio:

    <script src="/Resources/Shared/scripts/autoNumeric-2.0-BETA.js" type="text/javascript"></script>

Y para aplicar el formato numérico a los campos se debe marcar con el atributo:

    <asp:TextBox runat="server" ID="tbValor_Accion" CssClass="TextBox_Setim_Valor" />

Y luego se usa jQuery para aplicar el formato a los campos marcados

    <%--Funcion para poner el formato numérico a los campos de Valor--%>
    <script type="text/javascript">
        jQuery(function ($) {
            $('input[class=TextBox_Setim_Valor]').autoNumeric('init', { aSep: '.', aDec: ',' });
        });
    </script>