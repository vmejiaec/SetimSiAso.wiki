    <asp:TemplateColumn>
    <HeaderStyle Width="50px" />
    <ItemTemplate>
           <asp:HyperLink runat="server" ID="Hyperlink1"
              NavigateUrl='<%# ModuleContext.EditUrl("EntidadId", Eval("Id").ToString(), "Edit", "paginaIndex", dgMaster.CurrentPageIndex.ToString()) %>'
              Text="Editar"/>
    </ItemTemplate>
    </asp:TemplateColumn>