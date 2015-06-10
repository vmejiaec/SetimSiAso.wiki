Se marca el TextBox que se desea validar

    <div class="dnnFormItem" >
        <dnn:Label ID="lbValor_Ahorro" runat="server" Text="Valor_Ahorro:" HelpText="Valor_Ahorro"/>
        <asp:TextBox runat="server" ID="tbValor_Ahorro" CssClass="TextBox_Setim_Valor" />
        <asp:RequiredFieldValidator ID="rfvValor_Ahorro" runat="server" ControlToValidate="tbValor_Ahorro" CssClass="dnnFormMessage dnnFormError" Text="Requerido" ErrorMessage="Falta Valor_Ahorro"  SetFocusOnError="true" />
    </div>

Y al final del formulario se coloca el resumen de errores con los estilos DNN

    <asp:ValidationSummary runat="server" ID="vsResumen" CssClass="dnnFormMessage dnnFormValidationSummary"/>