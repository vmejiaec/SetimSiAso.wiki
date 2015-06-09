1. Poner los usings
    using System;
    using DotNetNuke.Common;
    using DotNetNuke.UI.Modules;
    using DotNetNuke.Collections;
    using SetimBasico;
2. Heredar el control del módulo DNN
    public partial class asoSocio_ConfigAportes : ModuleUserControlBase
3. Crear las variables básicas
    private int _UserID;
    private int _EntidadId;
    private readonly asoSocioControl _EntidadControl = new asoSocioControl();
4. Recuperar el Id de la entidad que viene en el QueryString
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