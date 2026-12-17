# Container usage

## Somatic workflow — [`somatic_main.nf`](../../somatic_main.nf)

| Container parameter | Processes |
|---|---|
| `parabricks_container` | FQ2BAM, BQSR, APPLYBQSR, MUTECTCALLER, DEEPSOMATIC |
| `gatk_container` | PREPON, POSTPON |
| `bcftools_container` | VCFQC |

Example SIFs from [`params.somatic.yaml`](../issues/issues_88/params.somatic.yaml):

- `clara-parabricks_4.7.1-1.sif`
- `broadinstitute_gatk_4.3.0.0.sif`
- `bcftools-1.23--h3a4d415_0.sif`

## Germline workflow — [`germline_workflow.nf`](../../germline_workflow.nf)

| Container parameter | Processes |
|---|---|
| `parabricks_container` | FQ2BAM **or** GIRAFFE, BQSR, APPLYBQSR, DEEPVARIANT, HAPLOTYPECALLER |
| `bcftools_container` | VCFQC |

Example SIFs from [`params.germline.yaml`](../issues/issues_88/params.germline.yaml):

- `clara-parabricks_4.7.1-1.sif`
- `bcftools-1.23--h3a4d415_0.sif`

Across both workflows, the example configuration uses **three container images: Parabricks, GATK, and bcftools**. These filenames and paths are examples, not built-in defaults. The workflow configs leave the container parameters `null`; actual image paths must be supplied per run through CLI parameters or a params YAML file.
