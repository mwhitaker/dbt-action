##
#  Generic dockerfile for dbt image building.
#  See README for operational details
##

# Top level build args
ARG build_for=linux/amd64

##
# base image (abstract)
##
# Please do not upgrade beyond python3.10.7 currently as dbt-spark does not support
# 3.11py and images do not get made properly
FROM --platform=$build_for python:3.10.7-slim-bullseye as base

# N.B. The refs updated automagically every release via bumpversion
# N.B. dbt-postgres is currently found in the core codebase so a value of dbt-core@<some_version> is correct
# dbt has consolidated all adapter-specific repositories into a single dbt-adapters repository.
# Currently, there is no official release that includes all adapters since the this change, so we use the main branch for now.
ARG dbt_adapters_ref=main
ARG dbt_core_ref=dbt-core@v1.10.11
ARG dbt_databricks_ref=dbt-databricks@v1.10.12

# special case args
ARG dbt_spark_version=all
ARG dbt_third_party

# System setup
RUN apt-get update \
  && apt-get dist-upgrade -y \
  && apt-get install -y --no-install-recommends \
    git \
    ssh-client \
    software-properties-common \
    make \
    build-essential \
    ca-certificates \
    libpq-dev \
  && apt-get clean \
  && rm -rf \
    /var/lib/apt/lists/* \
    /tmp/* \
    /var/tmp/*

# Env vars
ENV PYTHONIOENCODING=utf-8
ENV LANG=C.UTF-8

# Update python
RUN python -m pip install --upgrade pip setuptools wheel --no-cache-dir

# Set docker basics
WORKDIR /usr/app/dbt/
ENTRYPOINT ["dbt"]

##
# dbt-core
##
FROM base as dbt-core
RUN python -m pip install --no-cache-dir "git+https://github.com/dbt-labs/${dbt_core_ref}#egg=dbt-core&subdirectory=core"

##
# dbt-postgres
##
FROM base as dbt-postgres
RUN python -m pip install --no-cache-dir "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-postgres&subdirectory=dbt-postgres"

##
# dbt-redshift
##
FROM base as dbt-redshift
RUN python -m pip install --no-cache-dir "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-redshift&subdirectory=dbt-redshift"

##
# dbt-bigquery
##
FROM base as dbt-bigquery
RUN python -m pip install --no-cache-dir "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-bigquery&subdirectory=dbt-bigquery"

##
# dbt-snowflake
##
FROM base as dbt-snowflake
RUN python -m pip install --no-cache-dir "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-snowflake&subdirectory=dbt-snowflake"

##
# dbt-spark
##
FROM base as dbt-spark
RUN apt-get update \
  && apt-get dist-upgrade -y \
  && apt-get install -y --no-install-recommends \
    python-dev \
    libsasl2-dev \
    gcc \
    unixodbc-dev \
  && apt-get clean \
  && rm -rf \
    /var/lib/apt/lists/* \
    /tmp/* \
    /var/tmp/*
RUN python -m pip install --no-cache-dir "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-spark[${dbt_spark_version}]&subdirectory=dbt-spark"

##
# dbt-databricks
##
FROM base as dbt-databricks
RUN python -m pip install --no-cache-dir "git+https://github.com/databricks/${dbt_databricks_ref}#egg=dbt-databricks"

##
# dbt-third-party
##
FROM dbt-core as dbt-third-party
RUN python -m pip install --no-cache-dir "${dbt_third_party}"

##
# dbt-all
##
FROM base as dbt-all
RUN apt-get update \
  && apt-get dist-upgrade -y \
  && apt-get install -y --no-install-recommends \
    python-dev \
    libsasl2-dev \
    gcc \
    unixodbc-dev \
  && apt-get clean \
  && rm -rf \
    /var/lib/apt/lists/* \
    /tmp/* \
    /var/tmp/*
RUN python -m pip install --no-cache "git+https://github.com/dbt-labs/${dbt_core_ref}#egg=dbt-core&subdirectory=core"
RUN python -m pip install --no-cache "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-redshift&subdirectory=dbt-redshift"
RUN python -m pip install --no-cache "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-bigquery&subdirectory=dbt-bigquery"
RUN python -m pip install --no-cache "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-snowflake&subdirectory=dbt-snowflake"
RUN python -m pip install --no-cache "git+https://github.com/databricks/${dbt_databricks_ref}#egg=dbt-databricks"
RUN python -m pip install --no-cache "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-spark[${dbt_spark_version}]&subdirectory=dbt-spark"
RUN python -m pip install --no-cache "git+https://github.com/dbt-labs/dbt-adapters.git@${dbt_adapters_ref}#egg=dbt-postgres&subdirectory=dbt-postgres"
