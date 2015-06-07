El marcaje en la página aspx:

    <asp:TemplateColumn>
    <HeaderStyle Width="50px" />
    <ItemTemplate>
           <asp:HyperLink runat="server" ID="Hyperlink1"
              NavigateUrl='<%# ModuleContext.EditUrl("EntidadId", Eval("Id").ToString(), "Edit", "paginaIndex", dgMaster.CurrentPageIndex.ToString()) %>'
              Text="Editar"/>
    </ItemTemplate>
    </asp:TemplateColumn>

El código detrás del querystring:

    //Obtiene el identificador de la llamada
    _EntidadId = Request.QueryString.GetValueOrDefault("EntidadId", -1);
    _senderPaginaIndex = Request.QueryString.GetValueOrDefault("paginaIndex", 0);

De esta forma se pueden obtener los datos incluso con valor por defecto cuando no existen. Y cuándo se quiere enviar los parámetros desde un botón:

    Response.Redirect(Globals.NavigateURL("", "paginaIndex", _senderPaginaIndex.ToString()));