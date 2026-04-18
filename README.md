class MasterChain
{
public:
    void process(float& sampleL, float& sampleR)
    {
        applyEQ(sampleL, sampleR);
        applySaturation(sampleL, sampleR);
        applyCompression(sampleL, sampleR);
        applyStereoWidth(sampleL, sampleR);
        applyLimiter(sampleL, sampleR);
    }

private:
    void applyEQ(float& L, float& R) { /* filters */ }
    void applySaturation(float& L, float& R) { L = tanh(L); R = tanh(R); }
    void applyCompression(float& L, float& R) { /* dynamics */ }
    void applyStereoWidth(float& L, float& R) { /* mid/side */ }
    void applyLimiter(float& L, float& R)
    {
        L = juce::jlimit(-0.95f, 0.95f, L);
        R = juce::jlimit(-0.95f, 0.95f, R);
    }
};
