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



            $(function () {
                $("#<%= tbasoSocio_Nombre.ClientID %>").autocomplete({
                    source: function (request, response) {
                        $.ajax({
                            url: "GroupList.asmx/FetchGroupIDList",
                            data: "{ 'groupname': '" + request.term + "' }",
                            dataType: "json",
                            cache: false,
                            type: "POST",
                            contentType: "application/json; charset=utf-8",
                            dataFilter: function (data) { return data; },
                            success: function (data) {
                                response($.map(data.d, function (item) {
                                    return {
                                        label: item.GroupName,
                                        value: item.ID
                                    }
                                }))
                            },

                            error: function (XMLHttpRequest, textStatus, errorThrown) {
                                extStatus);
                            }
                        });
                    },
                    select: function (event, ui) {
                        var selectedObj = ui.item;
                        $('#uniID').val(selectedObj.value);
                        return false;
                    },
                    minLength: 1
                });

            });

            jQuery.ajax({
                type: "POST",
                async: "false",
                url: location.href,
                dataType: "json",
                data: ({'FUNCTION': 'FunctionName', 'param0': '1' }),
                success: function(data) {
                },
                error: function(XMLHttpRequest, textStatus, errorThrown) {
                },
                beforeSend: function(xhr) {
                    xhr.setRequestHeader("X-OFFICIAL-REQUEST", "TRUE");//Used to ID as a AJAX Request
                },
                complete: function(XMLHttpRequest, textStatus) {
                }
            }); 