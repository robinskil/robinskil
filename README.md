## Hi, I am Robin 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/robin-kooyman-dev/)
[![MARIS](https://img.shields.io/badge/MARIS-GitHub-181717?logo=github&logoColor=white)](https://github.com/maris-development)
[![crates.io](https://img.shields.io/badge/crates.io-robinskil-E6B14C?logo=rust&logoColor=black)](https://crates.io/users/robinskil)
[![BeaconDB on PyPI](https://img.shields.io/pypi/v/beacondb?label=beacondb&logo=pypi&logoColor=white&color=3775A9)](https://pypi.org/project/beacondb/)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0002-1354-3114)

I have worked as a software engineer at [MARIS](https://github.com/maris-development) in the Netherlands since 2021. I build high-performance data software in Rust.
My focus is scientific data: large archives of n-dimensional ocean and climate files that people query with SQL.

### Beacon

[**Beacon**](https://github.com/maris-development/beacon) is a data lake query engine for scientific data. I am its main developer.
It reads NetCDF, Zarr, Parquet and many other formats in place, on disk or on S3. There is no import job and no second copy.

| | |
| --- | --- |
| **Beacon server** | One server for many users, over HTTP and Arrow Flight SQL. |
| [**BeaconDB**](https://pypi.org/project/beacondb/) (beta) | The same engine inside your Python process. |

```bash
pip install beacondb
```

```python
import beacondb

con = beacondb.connect(":memory:")

# Files on a local disk
con.sql("SELECT * FROM read_netcdf('ctd/**/*.nc') WHERE depth < 100").df()

# Files in a public S3 bucket
con.execute("""
    CREATE SECRET some_bucket (TYPE S3, SKIP_SIGNATURE 'true', REGION 'eu-west-1',
                               SCOPE 's3://some-bucket')
""")
con.sql("SELECT * FROM read_netcdf('s3://some-bucket/ctd/*.nc') WHERE depth < 100").df()
```

[Documentation](https://maris-development.github.io/beacon/) · [Why Beacon](https://maris-development.github.io/beacon/why-beacon) · [Write a plugin](https://github.com/maris-development/beacon-plugin-template)

### Beacon plugins

- [beacon-spatial](https://github.com/robinskil/beacon-spatial): PostGIS-compatible spatial functions
- [beacon-lance-nd](https://github.com/robinskil/beacon-lance-nd): lance-nd tables
- [beacon-odv](https://github.com/maris-development/beacon-odv): Ocean Data View files
- [beacon-vortex](https://github.com/maris-development/beacon-vortex): Vortex files
- [beacon-gsw](https://github.com/maris-development/beacon-gsw): TEOS-10 seawater functions

### Rust libraries

- [oxcdf](https://github.com/robinskil/oxcdf): a pure-Rust NetCDF reader with parallel I/O and object store support
- [lance-nd](https://github.com/robinskil/lance-nd): n-dimensional Arrow arrays, stored in Lance
- [nd-arrow-array](https://github.com/robinskil/nd-arrow-array): n-dimensional arrays as an Arrow extension type, with NumPy-style kernels
- [datafusion-spatial](https://github.com/robinskil/datafusion-spatial): PostGIS-compatible functions for Apache DataFusion
- [array-format](https://github.com/robinskil/array-format): many n-dimensional arrays in one immutable file
- [atlas](https://github.com/maris-development/atlas): Aggregated Tensor Large Array Store, for Rust and Python

### Background

I wrote C# libraries before Rust, such as [Neo4jObjectMapper](https://github.com/robinskil/Neo4jObjectMapper) and [FluentSqlBuilder](https://github.com/robinskil/FluentSqlBuilder).
