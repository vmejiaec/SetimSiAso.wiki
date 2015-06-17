Estas declaraciones van al inicio de la página

    // Cada vez que se llama a la página
    protected override void OnLoad(EventArgs e)
    {
        base.OnLoad(e);
        // Carga de jQuery
        JavaScript.RequestRegistration(CommonJs.jQuery);
        JavaScript.RequestRegistration(CommonJs.DnnPlugins);
         JavaScript.RequestRegistration(CommonJs.jQueryUI);