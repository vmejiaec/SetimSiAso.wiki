En el lado del cliente

        <script type="text/javascript">
        $(function () {
            $("#<%= tbasoSocio_Nombre.ClientID %>").autocomplete({
                minLength: 2,
                source: function (request, response) {
                    $.ajax({
                        type: "POST",
                        //async: false,
                        cache: false,
                        url: location.href,
                        dataType: "json",
                        data: (
                            { 'FUNCTION': 'FunctionName', 'param0': request.term }
                        ),
                        success: function (data) {
                            response($.map(data, function (item) {   // con .d y sin .d
                                return {
                                    value: item.value,
                                    label: item.label,
                                    desc: item.desc
                                }
                            }))
                        },
                        beforeSend: function (xhr) {
                            xhr.setRequestHeader("X-OFFICIAL-REQUEST", "TRUE");//Used to ID as a AJAX Request
                        },
                        error: function (xhr, status, error) {
                            alert(error);
                        }
                    });
                },
                focus: function (event, ui) {
                    $("#<%= tbasoSocio_Nombre.ClientID %>").val(ui.item.label);
                    return false;
                },
                select: function (event, ui) {
                    $("#project").val(ui.item.label);
                    $("#<%= tbasoSocio_Id.ClientID %>").val(ui.item.value);
                    $("#autocomplete-description").html(ui.item.desc);
                    return false;
                }
            });
        });
        </script>

