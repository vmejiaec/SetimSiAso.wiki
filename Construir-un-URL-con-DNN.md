Tomado de [aqui](http://www.adefwebserver.com/dotnetnukehelp/NavigateURL/). Para poner el link en un botón usando la primera columna de la lista:

    case "Select":
        paginaEstado.dgMasterItemIndex = e.Item.ItemIndex;
        string sEntidadId = e.Item.Cells[0].Text;
        entidadId = 1;
        btAccion.NavigateUrl = ModuleContext.EditUrl("EntidadId", sEntidadId, "DetView");
        break;

Para cuando se carga la página y se desea poner un parámetro a la llamada.

    // Inicializa el botón de edición
    addButton.NavigateUrl = ModuleContext.EditUrl("EntidadId", "", "DetEdit", "EntidadPadreId", _EntidadPadreId.ToString());

Para llamar desde un enlace que está dentro de un DataGrid

        <asp:TemplateColumn>
            <HeaderStyle Width="50px" />
            <ItemTemplate>
                <asp:HyperLink runat="server" ID="Hyperlink1"
                    NavigateUrl='<%# ModuleContext.EditUrl("EntidadId", Eval("Id").ToString(), "DetEdit","EntidadPadreId", _EntidadPadreId.ToString()) %>'
                    Text="Editar" />
            </ItemTemplate>
        </asp:TemplateColumn>

Para cuando se realiza desde el evento de un botón con c#

        // Cancela y regresa a la pantalla base
        protected void Cancelar(object sender, EventArgs e)
        {
            var url = Globals.NavigateURL("DetView","EntidadId",_EntidadPadreId.ToString());
            url = string.Format("{0}/mid/{1}?popUp=true", url, ModuleContext.ModuleId);
            Response.Redirect(url);
        }