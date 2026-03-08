Naming convention:

Sample name: R050_SSG3C-SSL3_R709-G2.4_AAP1-Acct_33

There are 5 components to the name, separated by underscores: '_'

1) exposure adjustment: 

	Reduction is prefixed by 'R'
	Neutral / No adjustment is prefixed by 'N'
	Increase is prefixed by 'I'
	
	prefixes are followed by the number of stops (in 1/100 stop units).

	examples: 

	0.5 stop reduction: R050

	1.0 stop reduction: R100

	1.25 stop reduction: R125
	
	2.0 stop reduction: R200

	No adjustment: N000

	1.75 stop increase: I175

 2) source color space and gamma

	These are abbreviated except in the parent directory name.
	format is:  colorspace-gamma
	

	example: SSG3C-SSL3 is
 
		color space: Sony S-Gamut3.Cine
		gamma: Sony S-Log3

3) target color space and gamma

	This is the same format as the source color space and gamma.

	example: R709-G2.4 is
	
		color space: Rec.709
		gamma: Gamma 2.4

4) additional information: intermediate color space

	example: AAP1-cctx33

		intermediate colorspace: ACES (AP1) 
		intermediate gamma: ACEScct

5) additional information: lut grid size

	example: 33

		lut grid size: 33x