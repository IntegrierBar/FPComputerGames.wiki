To use the linting locally using `dotnet-format`, follow these steps:

1. **Install dotnet-format** (if not already installed):
   ```sh
   dotnet tool install -g dotnet-format
   ```

2. **Run dotnet-format**:
   Navigate to the root directory of your project and run:
   ```sh
   dotnet format .\TheMagicApprentice\TheMagicApprentice.csproj
   ```

   This will format your code according to the rules specified in your `.editorconfig` file. If you want dotnet-format to only check for possible formats but not perform them automatically, run:

   ```sh
   dotnet format --verify-no-changes .\TheMagicApprentice\TheMagicApprentice.csproj
   ```

By running these commands locally, you can ensure your code is properly formatted before pushing changes to your repository.