1. Poner los usings

-

    using System;
    using DotNetNuke.Common;
    using DotNetNuke.UI.Modules;
    using DotNetNuke.Collections;
    using SetimBasico;

2. Heredar el control del módulo DNN

-

    public partial class asoSocio_ConfigAportes : ModuleUserControlBase

3. Crear las variables básicas

-

    private int _UserID;
    private int _EntidadId;
    private readonly asoSocioControl _EntidadControl = new asoSocioControl();

4. Recuperar el Id de la entidad que viene en el QueryString

-

    protected override void OnLoad(EventArgs e)
    {
        base.OnLoad(e);
        _UserID = ModuleContext.PortalSettings.UserId;
        //Obtiene el identificador de la llamada
        _EntidadId = Request.QueryString.GetValueOrDefault("EntidadId", -1);
        //Verifica si debe cargar datos en el formulario
        if (_EntidadId > -1 && !IsPostBack)
        {
           ColocarDatosEnFormulario(_EntidadId);
        }
    }

5. Preparar la función de carga de datos en los campos de la página

-

    // Carga el formulario con los datos de un objeto
    protected void ColocarDatosEnFormulario(int entidadId)
    {
    // Consulta los datos de la entidad
    var o = _EntidadControl._1SelById(entidadId);
    // Campos propios
    tbId.Text = o.Id.ToString();
    ddlEstado.SelectedValue = o.Estado;
    // Campos calculados
    tbNombre.Text = o.Users_Nombre;
    }

6. En el archivo ascx se registran los controles DNN

-

    <%@ Register Assembly="DotNetNuke.WebControls" Namespace="DotNetNuke.UI.WebControls" TagPrefix="DNN" %>
    <%@ Register TagPrefix="dnn" TagName="Label" Src= "~/controls/LabelControl.ascx" %>
    <%@ Register TagPrefix="dnn" Namespace="DotNetNuke.Web.UI.WebControls" Assembly="DotNetNuke.Web" %>
    <%@ Register TagPrefix="dnn" Namespace="DotNetNuke.UI.WebControls" Assembly="DotNetNuke" %>
    <%@ Register TagPrefix="telerik" Namespace="Telerik.Web.UI" Assembly="Telerik.Web.UI" %>

7. Utilizar los campos coon <fieldset> y <div>

-

    <div id="Div1" class="dnnForm dnnClear">
        <asp:Label ID="Label1" runat="server" CssClass="dnnFormMessage dnnFormInfo" Text="Formulario para actualizar datos del socio." />
        <fieldset>
            <legend></legend>
            <div class="dnnFormItem">
                <dnn:Label runat="server" ID="Label2" Text="Id:" HelpText="Identificador"/>
                <asp:TextBox runat="server" ID="TextBox1" Enabled="false"/>
            </div>
            <div class="dnnFormItem">
                <dnn:Label ID="Label4" runat="server" Text="Nombre:" HelpText="Este dato se lo modifica en el menú de Usuarios"/>
                <asp:TextBox runat="server" ID="TextBox3" Enabled="false"/>
            </div>
            <div class="dnnFormItem">
                <dnn:Label ID="Label7" runat="server" Text="Descripcion:"/>
                <asp:TextBox runat="server" ID="TextBox6" TextMode="MultiLine"/>
            </div>
            <div class="dnnFormItem">
                <dnn:Label ID="Label8" runat="server" CssClass="dnnFormLabel" AssociatedControlID="dnnDP_Fecha_Nacimiento" Text="Fecha_Nacimiento" />
                <dnn:DnnDatePicker runat="server" CssClass="dnnFormInput" ID="DnnDatePicker1" />
            </div>
            <div class="dnnFormItem">
                <dnn:Label ID="Label9" runat="server" Text="Estado:"/>
                <asp:DropDownList runat="server" ID="DropDownList1">
                    <asp:ListItem Text="Activo" Value="ACT" />
                    <asp:ListItem Text="Inactivo" Value="INA"/>
                </asp:DropDownList>
            </div>
        </fieldset>
    </div>