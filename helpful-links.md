Git commit and push: https://docs.microsoft.com/en-us/azure/devops/repos/git/commits?view=vsts&tabs=visual-studio



public DatabaseName.MediaDataTable getMedia()
        {
            DatabaseName.MediaDataTable mediaTable = new DatabaseName.MediaDataTable();
            DatabaseNameTableAdapters.MediaTableAdapter mediaAdapter = new DatabaseNameTableAdapters.MediaTableAdapter();

            mediaTable = mediaAdapter.getMediaContent();

            for (Int32 i = 0; i < mediaTable.Rows.Count; i++)
            {
                string value = mediaTable.Rows[i]["link"].ToString();
                dataGrid.Add(value);
            }

        }
