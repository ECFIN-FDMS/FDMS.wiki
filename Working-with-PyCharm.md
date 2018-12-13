this is example code

### FDMS

{Country}|USGN.1.0.0.0[t] = buttsplice(AMECO Historical!{Country}|USGN.1.0.0.0[t], ignoremissingsum({Country}|UVGD[t], {Country}|UBRA[t], {Country}|UBTA[t], -{Country}|UCPH[t], -{Country}|UCTG[t]), MsSpliceDirection.Forward)

### Python
`
#### USGN.1.0.0.0

        addends = {'USGN.1.0.0.0': ['UVGD', 'UBRA', 'UBTA', '-UCPH', '-UCTG']}

        self._sum_and_splice(addends, result_1, ameco_h_df, splice=False)
        new_input_df = self.result.set_index(['Country Ameco', 'Variable Code'], drop=True)
        new_input_df = pd.concat([new_input_df, result_1, result_13, result_14], sort=True)
`