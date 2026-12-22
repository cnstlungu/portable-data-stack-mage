# Plain tag rather than -python3.10: from 0.9.81 it runs Python 3.12 (replacing
# EOL Python 3.10), which also lets duckdb match Superset on 2.0 (see
# mage/requirements.txt).
FROM mageai/mageai:0.9.81

# The image's own dbt is 1.10.20, which is deprecated as of the dbt v2 release.
# Upgrade it to the 1.12 the other stacks run; everything else in the image is
# left alone.
COPY mage/requirements.txt /tmp/requirements.txt

RUN pip install uv && uv pip install --system -r /tmp/requirements.txt
