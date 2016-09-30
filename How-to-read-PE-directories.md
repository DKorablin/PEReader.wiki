After you choose suitable loader you can open PE file and after check header for validation you can read all sections and directories:

    using(PEFile file = new PEFile(StreamLoader.FromFile(pathToPe)))
    {
        if(file.Header.IsValid)
        {
            if(!file.Resource.IsEmpty)
            {//Native resource directory
            }

            if(file.ComDescriptor!=null)
            {//Reading .NET CLI
            }

            if(!file.ExceptionTable!=null)
            {//Native exceptions table directory
            }
        }