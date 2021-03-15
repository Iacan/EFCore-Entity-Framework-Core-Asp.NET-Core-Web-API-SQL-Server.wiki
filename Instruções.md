# Comandos básicos do migration. 

<br>add-migration Inicial  - comando para criar um migration
<br>remove-migration       - comnado para remover o migration gerado 
<br>update-database        - gera o banco de dados
<br>script-migration       - gera o script de banco de dados para criar o banco de dados
<br>drop-databese          - deleta o banco de dados
<br>scaffold-dbContext     - criar o projeto baseado em um banco de dados. 

# Referencias Importantes

<br><ItemGroup>
<br><PackageReference Include="Microsoft.AspNetCore.App" />
<br><PackageReference Include="Microsoft.EntityFrameworkCore" Version="5.0.4" />
<br><PackageReference Include="Microsoft.EntityFrameworkCore.Analyzers" Version="5.0.4" />
<br><PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="5.0.4">
<br><PrivateAssets>all</PrivateAssets>
<br><IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
<br></PackageReference>
<br><PackageReference Include="Microsoft.EntityFrameworkCore.Relational" Version="5.0.4" />
<br><PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="5.0.4" />
<br><PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="5.0.4">
<br><PrivateAssets>all</PrivateAssets>
<br><IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
<br></PackageReference>
<br></ItemGroup>


