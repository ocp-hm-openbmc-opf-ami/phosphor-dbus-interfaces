# Generated file; do not modify.
subdir('Controller')
subdir('PD')
subdir('PhysicalDrive')
subdir('Topology')
subdir('TopologyNode')

sdbusplus_current_path = 'com/ami/storage/brcm7_hba/ctrl'

generated_markdown += custom_target(
    'com/ami/storage/brcm7_hba/ctrl/Controller__markdown'.underscorify(),
    input: [
        '../../../../../../yaml/com/ami/storage/brcm7_hba/ctrl/Controller.interface.yaml',
    ],
    output: ['Controller.md'],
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
        meson.current_source_dir() / '../../../../../../yaml',
        'com/ami/storage/brcm7_hba/ctrl/Controller',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/ami/storage/brcm7_hba/ctrl/PD__markdown'.underscorify(),
    input: [
        '../../../../../../yaml/com/ami/storage/brcm7_hba/ctrl/PD.interface.yaml',
    ],
    output: ['PD.md'],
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
        meson.current_source_dir() / '../../../../../../yaml',
        'com/ami/storage/brcm7_hba/ctrl/PD',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/ami/storage/brcm7_hba/ctrl/PhysicalDrive__markdown'.underscorify(),
    input: [
        '../../../../../../yaml/com/ami/storage/brcm7_hba/ctrl/PhysicalDrive.interface.yaml',
    ],
    output: ['PhysicalDrive.md'],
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
        meson.current_source_dir() / '../../../../../../yaml',
        'com/ami/storage/brcm7_hba/ctrl/PhysicalDrive',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/ami/storage/brcm7_hba/ctrl/Topology__markdown'.underscorify(),
    input: [
        '../../../../../../yaml/com/ami/storage/brcm7_hba/ctrl/Topology.interface.yaml',
    ],
    output: ['Topology.md'],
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
        meson.current_source_dir() / '../../../../../../yaml',
        'com/ami/storage/brcm7_hba/ctrl/Topology',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

generated_markdown += custom_target(
    'com/ami/storage/brcm7_hba/ctrl/TopologyNode__markdown'.underscorify(),
    input: [
        '../../../../../../yaml/com/ami/storage/brcm7_hba/ctrl/TopologyNode.interface.yaml',
    ],
    output: ['TopologyNode.md'],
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
        meson.current_source_dir() / '../../../../../../yaml',
        'com/ami/storage/brcm7_hba/ctrl/TopologyNode',
    ],
    install: should_generate_markdown,
    install_dir: [inst_markdown_dir / sdbusplus_current_path],
    build_by_default: should_generate_markdown,
)

