project('singularity-news', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-news"', language: 'c')
subdir('po')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep  = dependency('sit-1')
  gee_dep  = dependency('gee-0.8')
  soup_dep = dependency('libsoup-3.0')
  json_dep = dependency('json-glib-1.0')
  xml_dep  = dependency('libxml-2.0')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  gnome = import('gnome')
  resources = gnome.compile_resources(
    'singularity-news-resources',
    'resources/dev.sinty.news.gresource.xml',
    source_dir: meson.current_source_dir() / 'data' / 'icons',
  )

  core_sources = files('legacy/src/feed.vala', 'legacy/src/html.vala', 'legacy/src/discovery.vala', 'legacy/src/opml.vala', 'legacy/src/store.vala', 'legacy/src/fetcher.vala', 'legacy/src/extract.vala', 'legacy/src/mute.vala', 'legacy/src/saved.vala')

  executable('singularity-news',
    core_sources + files('legacy/src/images.vala', 'legacy/src/article_view.vala', 'legacy/src/rows.vala', 'legacy/src/dialogs.vala', 'legacy/src/window.vala', 'legacy/src/search.vala', 'legacy/src/agent_intents.vala', 'legacy/src/app.vala') + [resources],
    dependencies: [gtk_dep, gee_dep, soup_dep, json_dep, xml_dep, libsingularity_dep],
    install: true
  )

  shared_module('singularity-news-widget',
    files('legacy/widget/headlines_widget.vala'),
    dependencies: [gtk_dep, gee_dep, json_dep, libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
  news_test = executable('news-test',
    core_sources + files('legacy/tests/news_test.vala'),
    dependencies: [gee_dep, soup_dep, json_dep, xml_dep, dependency('gio-2.0')],
  )
  test('news', news_test, env: ['NEWS_FIXTURES=' + meson.current_source_dir() / 'news' / 'tests' / 'fixtures'])
else
  foundation_binary = get_option('foundation_binary')
  foundation_widget = get_option('foundation_widget')

  if foundation_binary == '' or foundation_widget == ''
    foundationc = find_program('foundationc')
  endif

  if foundation_binary == ''
    run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-news', check: true)
    custom_target('singularity-news',
      output: 'singularity-news',
      command: [foundationc, 'build', meson.current_source_dir() / 'singularity-news', '-o', '@OUTPUT@'],
      build_always_stale: true,
      build_by_default: true,
      install: true,
      install_dir: get_option('bindir')
    )
  else
    install_data(foundation_binary,
      rename: 'singularity-news',
      install_mode: 'rwxr-xr-x',
      install_dir: get_option('bindir')
    )
  endif

  widget_dir = get_option('libdir') / 'singularity' / 'widgets'
  if foundation_widget == ''
    run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'widget', check: true)
    widget_bundle = custom_target('widget-bundle',
      output: 'widget-bundle',
      command: [foundationc, 'build-library', meson.current_source_dir() / 'widget', '--kind', 'shared', '-o', '@OUTPUT@'],
      build_always_stale: true
    )
    custom_target('widget-module',
      input: widget_bundle,
      output: 'libsingularity-news-widget.so',
      command: ['cp', '@INPUT@' / 'lib' / 'libsingularity_news_widget.so', '@OUTPUT@'],
      build_by_default: true,
      install: true,
      install_dir: widget_dir
    )
  else
    install_data(foundation_widget,
      rename: 'libsingularity-news-widget.so',
      install_mode: 'rwxr-xr-x',
      install_dir: widget_dir
    )
  endif

  install_data('data/icons/symbolic/news-feed-symbolic.svg', 'data/icons/symbolic/news-mark-read-symbolic.svg',
    install_dir: get_option('datadir') / 'singularity-news' / 'icons' / 'hicolor' / 'scalable' / 'actions'
  )
endif

install_data('widget/dev.sinty.news.headlines.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

install_data('data/dev.sinty.news.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/dev.sinty.news.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.news.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/icons/dev.sinty.news.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.news.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
      'data/icons/iride/layers/011.svg',
      'data/icons/iride/layers/012.svg',
      'data/icons/iride/layers/013.svg',
      'data/icons/iride/layers/014.svg',
      'data/icons/iride/layers/015.svg',
      'data/icons/iride/layers/016.svg',
      'data/icons/iride/layers/017.svg',
      'data/icons/iride/layers/018.svg',
      'data/icons/iride/layers/019.svg',
      'data/icons/iride/layers/020.svg',
      'data/icons/iride/layers/021.svg',
      'data/icons/iride/layers/022.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_data('data/search-providers/dev.sinty.news.ini',
  install_dir: get_option('datadir') / 'singularity' / 'search-providers'
)

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.news.service.in',
  output: 'dev.sinty.news.service',
  configuration: service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
