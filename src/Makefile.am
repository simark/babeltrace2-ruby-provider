bt_plugin_providerdir = $(libdir)/babeltrace2/plugin-providers
bt_plugin_provider_LTLIBRARIES = babeltrace2-ruby-plugin-provider.la

AM_CPPFLAGS = -DBT2_RUBY_GEM_HOME=\"$(libdir)/ruby/gems/$(RUBY_VERSION_DIR)\"

babeltrace2_ruby_plugin_provider_la_SOURCES = \
	ruby-plugin-provider.c

babeltrace2_ruby_plugin_provider_la_LDFLAGS = \
	$(AM_LDFLAGS) \
	$(LT_NO_UNDEFINED) \
	-avoid-version -module \
	$(BABELTRACE2_LIBS) \
	$(GLIB_LIBS) \
	$(RUBY_LIBS)

babeltrace2_ruby_plugin_provider_la_CFLAGS = \
	$(AM_CFLAGS) \
	$(BABELTRACE2_CFLAGS) \
	$(GLIB_CFLAGS) \
	$(RUBY_CFLAGS)
