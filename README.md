# The sharp population ratio of spherical depth to simplicial depth in the plane

[Original question / 原题](https://arxiv.org/abs/1702.07399)

Let X,Y,Z be independent with the same absolutely continuous distribution in the plane, and fix a query point q. Write E for the probability that q belongs to the closed diameter disk with endpoints X,Y, and S for the probability that q belongs to the triangle XYZ. Then

    E ≥ (4/3) S.

The factor 4/3 is sharp, including among smooth planar densities. For n distinct data points in general position relative to q, with the standard without-replacement normalization, the ratio at positive simplicial depth is at least 4(n−2)/(3n), and the infimum over configurations tends to 4/3 as n grows. This addresses the population and large-data versions of the comparison discussed by Bremner and Shahsavarifar. Their finite lower bound was 2/3 and their experiments suggested 2. A single triangle already illustrates the unrestricted small-n obstruction. [Paper, §§4–6](https://arxiv.org/abs/1702.07399) · [Shahsavarifar, §7.4.1](https://unbscholar.dspace.lib.unb.ca/server/api/core/bitstreams/b2320dc1-b56f-43ae-b984-1e72aec748c0/content#page=113)

## Population lower bound

Translate q to the origin. Join x and y when their scalar product is negative. By Thales' theorem this is the disk event outside a null boundary. Write d(x) for the mass of the neighbors of x, so E is the expectation of d(X). Let T be the probability that all three sampled pairs are joined. Such a triple contains the origin in its triangle: its three directions cannot all lie in one open semicircle.

For any triangle containing the origin the three consecutive angular gaps are less than π and sum to 2π. At least two gaps are greater than π/2, apart from null boundaries. The corresponding joined pairs either form a path or all three edges. The number of vertices incident to two joined pairs is respectively one or three. Hence the expected number of such vertices in triangles containing the origin equals S+2T.

Condition on X=x and require x to be such a vertex. Both other points are in its opposite open semicircle. To enclose the origin, their directions must lie on opposite sides of the ray through −x. The two half-regions have masses a and b with a+b=d(x). The probability is at most 2ab≤d(x)²/2. Summing over the three possible choices of center gives

    S+2T ≤ (3/2) E_X[d(X)²].

For every joined pair x,y, inclusion-exclusion for their neighbor sets gives d(x)+d(y)≤1+mass(N(x)∩N(y)). Integrating over the joined pairs yields 2 E_X[d(X)²]≤E+T. Therefore S≤3E/4−5T/4, which proves the bound.

## Sharpness, including sets of arbitrarily large size

Take three sufficiently small disjoint disks about (1,0), (−2,1), (−2,−1). Give the first disk mass ε and the other two mass (1−ε)/2 each. Use any smooth probability densities supported inside the respective disks. The only joined pairs have one point in the first disk and one in either of the others. A triangle contains the origin exactly when it uses all three disks. These statements persist on sufficiently small disks by the strict dot products, strict angular gaps and strictly positive barycentric coordinates of the origin in the central triangle. Thus

    E=2ε(1−ε),     S=3ε(1−ε)²/2,     E/S=4/[3(1−ε)].

Letting ε decrease to zero proves sharpness; any 0<ε<1/3 gives a ratio below 2.

For a finite sample in general position relative to the query (no antipodal or orthogonal pair of directions, and q outside the data), write e for the number of joined pairs, t for containing triples, t₃ for fully joined triples, and d_v for the vertex degrees. Counting pairs of neighbors lying on opposite sides of the ray through −v gives t+2t₃≤Σ_v d_v²/4. Also

    Σ_v d_v² = Σ_{uv joined}(d_u+d_v) ≤ ne+3t₃.

It follows that t≤ne/4. Dividing by the respective binomial denominators proves the finite lower bound. For each n≥3 put one generic point in the first disk and b=⌊(n−1)/2⌋, c=⌈(n−1)/2⌉ generic points in the other disks. Then e=n−1 and t=bc exactly. The depth ratio (n−2)(n−1)/(3bc) tends to 4/3. This also explains why the finite normalization matters for small samples. AI-assisted proof for independent review.
