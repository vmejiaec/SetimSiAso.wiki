Accede al Footer del DataGrid y pone el número de registros por página

            int NoRegs = dgMaster.Controls[0].Controls.Count;
            var footer = (DataGridItem)dgMaster.Controls[0].Controls[NoRegs - 2];
            var ddlNoFilasPorPagina = (DropDownList)(footer.FindControl("ddlNoFilasPorPagina"));
            ddlNoFilasPorPagina.SelectedValue = dgMaster.PageSize.ToString();

Funciona si el DataGrid tiene el atributo AllowPaging = trure. Caso contrario cambiar por:

    var footer = (DataGridItem)dgMaster.Controls[0].Controls[NoRegs - 2];