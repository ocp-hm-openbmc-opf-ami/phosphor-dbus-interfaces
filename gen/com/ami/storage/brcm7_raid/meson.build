# Generated file; do not modify.
subdir('Enumerations')
subdir('Management')
subdir('ctrl')

sdbusplus_current_path = 'com/ami/storage/brcm7_raid'

generated_markdown += custom_target(
    'com/ami/storage/brcm7_raid/Enumerations__markdown'.underscorify(),
    input: [
        '../../../../../yaml/com/ami/storage/brcm7_raid/Enumerations.interface.yaml',
    ],
    output: ['Enumerations.md'],
    depend_files: sdbusplusplus_depfiles,
    command: [
        sdbuspp_gen_meson_prog,
        '--command',
        'markdown',
        '--output',
        meson.current_build_dir(),
        '--tool',
        sdbusplusplus_prog,
        '--directory',
        meson.current_source_dir() / '../../../../../yaml',
        'com/ami/storage/brcm7_raid/Enumerations',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/ami/storage/brcm7_raid/Management__markdown'.underscorify(),
    input: [
        '../../../../../yaml/com/ami/storage/brcm7_raid/Management.interface.yaml',
    ],
    output: ['Management.md'],
    depend_files: sdbusplusplus_depfiles,
    command: [
        sdbuspp_gen_meson_prog,
        '--command',
        'markdown',
        '--output',
        meson.current_build_dir(),
        '--tool',
        sdbusplusplus_prog,
        '--directory',
        meson.current_source_dir() / '../../../../../yaml',
        'com/ami/storage/brcm7_raid/Management',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

