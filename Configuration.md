### Configuration

All the configuration is done with YAML, because it's readable, commentable, and not XML.

### Cancer study

A typical configuration for this looks like:

```yaml
cancer_study:
  identifier: 'impact_compact'
  name: 'IMPACT/COMPACT'
  description: 'test'
  type_of_cancer: 'mixed'
  groups: ''
  dedicated_color: 'Black'
  short_name: 'IMPACT/COMPACT'
```

The settings here are used in all the secondary meta files needed by the whole study, as well as in the main meta file. In particular, `cancer_study.identifier` is used as a root stable identifier, so that you don't usually need to worry about any other stable identifiers in the whole study. 

### Sources

Most of the genomic data comes in a variety of different sources. Many of these require some significant processing before they are used. A typical example are the VCF files from Mutect and Varscan. These are all re-annotated using the Ensembl VEP tool, and bundled into a monolithic MAF file for import. The import wrapper takes care of all of these steps. However, there are a few subtle points relating to sample and patient identifiers, which we will come to shortly. 

A typical source definition looks like this:

```yaml
sources:
  exome:
    directory: '/mnt/work1/users/pughlab/projects/PJC003/Mutect_VCF/output/PASS'
    pattern: '(?i)\.vcf$'
    origin: 'mutect'
    sample_matcher: '(?i)([^_]+)_([A-Z]+)_(Tumor|Normal)'
    patient_generator: '$1'
    tumour_sample: '(?i)_Tumor$'
    normal_sample: '(?i)_Normal$'
```

This actually defines one source, using VCFs and analyzed by Mutect. 

The fields here are interpreted as follows:

 * `directory` -- the directory where the VCFs will be found
 * `pattern` -- a regular expression which filters the files in that directory
 * `origin` -- which program generated the files, typically `mutect` or `varscan`
 * `sample_matcher` -- a regular expression which matches a sample identifier. Bracketed groups can be used to find parts of the identifier, and these can be substituted into the `patient_generator` field
 * `patient_generator` -- a string, using dollar strings, which builds a patient identifier from the values matched in the `sample_matcher`
 * `tumour_sample` -- a regular expression which tests whether a sample identifier is for a tumour sample or not
 * `normal_sample` -- a regular expression which tests whether a sample identifier is for a normal sample or not
