            $(function () {
                var datos = <%= GetDatos()%>;
                $("#<%= tbasoSocio_Nombre.ClientID %>").autocomplete({
                    minLength: 2,
                    source: datos,
                    focus: function (event, ui) {
                        $("#<%= tbasoSocio_Nombre.ClientID %>").val(ui.item.label);
                        return false;
                    },
                    select: function (event, ui) {
                        //$("#project").val(ui.item.label);
                        $("#<%= tbasoSocio_Id.ClientID %>").val(ui.item.value);
                        $("#autocomplete-description").html(ui.item.desc);
                        return false;
                    }
                })

                ;
            });