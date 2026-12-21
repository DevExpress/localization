# DevExpress Localization Platform

The DevExpress Localization Platform is a localization engine designed to simplify resource management, improve translation quality, and promote collaboration across teams and products.

This repository hosts all localization resources and tooling used by DevExpress product libraries. Ready-to-use translations are available for 20+ languages. AI-generated strings cover 100% of DevExpress UI text in these languages.

![DevExpress Localization Tool](devexpress-localization-tool.png)

## Get Ready-to-Use Translations (Recommended)

You usually do not need to translate UI strings yourself:

1. Open the latest **Recommended Localization Artifacts** release on the [Releases](https://github.com/DevExpress/localization/releases) page.
2. Download the archive for your language (for example, `DevExpress_Localization.de.Resources.zip`).
3. Extract the archive and select a translation set. The `<culture>` folder contains the following subfolders:
    - `AI`: AI translates all strings.
    - `Community_AI`: Community-contributed translations remain unchanged. AI translates strings that have no community translation.

    If a language has no community-contributed translations, the archive contains only the `AI` folder.
4. Add translations to your application in one of the following ways:
    - Embed `DevExpress_Localization.resx` and `DevExpress_Localization.<culture>.resx` files in your project (v25.2 and later). See [Merged/Single RESX Files (Recommended)](https://docs.devexpress.com/GeneralInformation/404608/localization/localization#mergedsingle-resx-files-recommended).
    - Load the `DevExpress_Localization.<culture>.zip` file (compressed XML) at runtime using the `XtraLocalizer.CreateXmlUserResourceManagerFromFile` method (v26.2 and later). See [Merged/Single XML Files (Recommended)](https://docs.devexpress.com/GeneralInformation/404608/localization/localization#mergedsingle-xml-files-recommended).

> [!WARNING]
> AI-generated content may contain inaccuracies. Review translations before you use them in your application.

RESX and XML files localize DevExpress .NET UI controls. Some platforms require additional steps, and client-side JavaScript controls use JSON files. For additional information, refer to the following section: [Platform-Specific Localization](https://docs.devexpress.com/GeneralInformation/404608/localization/localization#platform-specific-localization).

## Edit Translations

Use the Localization Tool (a Windows application) to do the following:

- Migrate your custom translations from the Localization Service. See [Migrate from the Localization Service](https://docs.devexpress.com/GeneralInformation/405932/localization/localization-tool/migrate-custom-translations).
- Edit individual strings.
- Update your custom translations for a new DevExpress version. See [Upgrade Translations to a New DevExpress Version](https://docs.devexpress.com/GeneralInformation/405953/localization/localization-tool/update-translations).
- Merge translations from multiple contributors. See [Collaboration](https://docs.devexpress.com/GeneralInformation/405933/localization/localization-tool/collaboration).

Download `DevExpress.Localization.Tool-<version>-win-x64.exe` from the same release (x86 and arm64 builds are also available). For additional information, refer to the following help topic: [Localization Tool](https://docs.devexpress.com/GeneralInformation/405620/localization/localization-tool).

## Repository Structure

- **Branches**: Each DevExpress major version has its own branch (for example, `25_2`, `26_1`, and `26_2`).
- `Localization` folder: Projects that build satellite assemblies and source RESX files grouped by DevExpress assembly. `*.resx` files store English strings, and `*.<culture>.resx` files store translations. The Localization Tool downloads these files automatically.
- **Releases**:
    - *Recommended Localization Artifacts*: The Localization Tool and ready-to-use RESX/XML files for each language.
    - *Deprecated Localization Artifacts*: Satellite assemblies and NuGet packages. DevExpress no longer recommends these formats.

## Feedback and Support

If you have questions or feedback, submit a ticket in the [DevExpress Support Center](https://www.devexpress.com/ask).

## License

Refer to the [LICENSE](LICENSE) file.
