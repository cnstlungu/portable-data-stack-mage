# The -python3.10 variant, not the plain tag: from 0.9.81 the plain tag is
# Python 3.12. Moving up would let duckdb here follow Superset to 2.0 (see
# mage/requirements.txt), but it changes the Python that Mage and its
# in-process dbt run on, so it is an upgrade of its own, not a Mage bump.
FROM mageai/mageai:0.9.81-python3.10

# The image's own dbt is 1.10.20, which is deprecated as of the dbt v2 release.
# Upgrade it to the 1.12 the other stacks run; everything else in the image is
# left alone.
COPY mage/requirements.txt /tmp/requirements.txt

RUN pip install uv && uv pip install --system -r /tmp/requirements.txt
