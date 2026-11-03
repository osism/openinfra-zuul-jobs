FROM quay.io/opendevmirror/httpd:alpine
# From extra_build_contexts.
COPY --from=extra-test hello.txt /from-extra
# zuul-jobs is always in zuul.projects.
COPY --from=opendev.org/zuul/zuul-jobs README.rst /from-project
RUN touch "/test-nonce"
CMD echo "Zuul container test"; sleep infinity
