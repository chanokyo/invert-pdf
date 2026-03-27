# invert-pdf
import React, { useState, useEffect } from 'react';
import { Upload, FileText, Download, Moon, Sun, Loader2, CheckCircle2, AlertCircle, RefreshCcw } from 'lucide-react';

const App = () => {
  const [file, setFile] = useState(null);
  const [isProcessing, setIsProcessing] = useState(false);
  const [isCompleted, setIsCompleted] = useState(false);
  const [error, setError] = useState(null);
  const [outputUrl, setOutputUrl] = useState(null);
  const [progress, setProgress] = useState(0);
  const [libLoaded, setLibLoaded] = useState(false);

  // Load pdf-lib dynamically to avoid build errors
  useEffect(() => {
    const script = document.createElement('script');
    script.src = 'https://unpkg.com/pdf-lib/dist/pdf-lib.min.js';
    script.onload = () => setLibLoaded(true);
    document.head.appendChild(script);
  }, []);

  const handleFileChange = (e) => {
    const selectedFile = e.target.files[0];
    if (selectedFile && selectedFile.type === 'application/pdf') {
      setFile(selectedFile);
      setError(null);
      setIsCompleted(false);
      setOutputUrl(null);
    } else {
      setError('অনুগ্রহ করে একটি সঠিক PDF ফাইল সিলেক্ট করুন।');
      setFile(null);
    }
  };

  const invertPDF = async () => {
    if (!file || !libLoaded) {
      if (!libLoaded) setError('লাইব্রেরি লোড হচ্ছে, দয়া করে একটু অপেক্ষা করুন।');
      return;
    }

    setIsProcessing(true);
    setProgress(10);
    setError(null);

    try {
      const arrayBuffer = await file.arrayBuffer();
      // Access PDFLib from window object since we loaded it via script
      const { PDFDocument, rgb } = window.PDFLib;
      
      const pdfDoc = await PDFDocument.load(arrayBuffer);
      const newPdfDoc = await PDFDocument.create();
      const pages = pdfDoc.getPages();
      
      setProgress(30);

      for (let i = 0; i < pages.length; i++) {
        const [existingPage] = await newPdfDoc.copyPages(pdfDoc, [i]);
        const page = newPdfDoc.addPage(existingPage);
        
        // Logical Inversion: In standard PDF, we can add a dark overlay with 'Difference' blend mode
        // to visually invert everything on the page.
        const { width, height } = page.getSize();
        
        // This draws a white rectangle over the whole page with a difference operator
        // Effectively: Invert = |Current - White|
        page.drawRectangle({
          x: 0,
          y: 0,
          width,
          height,
          color: rgb(1, 1, 1),
          opacity: 1,
          blendMode: 'Difference',
        });

        setProgress(Math.round(30 + ((i + 1) / pages.length) * 60));
      }

      const pdfBytes = await newPdfDoc.save();
      const blob = new Blob([pdfBytes], { type: 'application/pdf' });
      const url = URL.createObjectURL(blob);
      
      setOutputUrl(url);
      setProgress(100);
      setIsProcessing(false);
      setIsCompleted(true);
    } catch (err) {
      console.error(err);
      setError('ফাইলটি প্রসেস করতে সমস্যা হয়েছে। সম্ভবত ফাইলটি সুরক্ষিত বা এনক্রিপ্ট করা।');
      setIsProcessing(false);
    }
  };

  const handleDownload = () => {
    if (!outputUrl) return;
    const link = document.createElement('a');
    link.href = outputUrl;
    link.download = `inverted_${file.name}`;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
  };

  const reset = () => {
    setFile(null);
    setIsCompleted(false);
    setError(null);
    setOutputUrl(null);
    setProgress(0);
  };

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 font-sans p-4 md:p-6 flex flex-col items-center justify-center">
      {/* Header */}
      <div className="text-center mb-8">
        <div className="inline-block p-3 bg-indigo-500/10 rounded-2xl mb-4">
          <Moon className="w-10 h-10 text-indigo-400" />
        </div>
        <h1 className="text-3xl md:text-4xl font-bold tracking-tight mb-2">PDF কালার ইনভার্টার</h1>
        <p className="text-slate-400 max-w-md mx-auto text-sm md:text-base">
          আপনার PDF ফাইলকে ডার্ক মোডে রূপান্তর করুন। ইনভার্ট করার পর সাদা ব্যাকগ্রাউন্ড কালো এবং কালো টেক্সট সাদা দেখাবে।
        </p>
      </div>

      <div className="w-full max-w-xl bg-slate-900 border border-slate-800 rounded-3xl p-6 md:p-8 shadow-2xl">
        {!isCompleted ? (
          <div className="space-y-6">
            {/* Upload Area */}
            <div 
              className={`relative border-2 border-dashed rounded-2xl p-8 md:p-12 transition-all text-center
                ${file ? 'border-indigo-500 bg-indigo-500/5' : 'border-slate-700 hover:border-slate-500 bg-slate-800/50'}`}
            >
              <input 
                type="file" 
                accept=".pdf" 
                onChange={handleFileChange} 
                className="absolute inset-0 w-full h-full opacity-0 cursor-pointer"
                disabled={isProcessing}
              />
              
              <div className="flex flex-col items-center">
                {file ? (
                  <>
                    <FileText className="w-12 h-12 text-indigo-400 mb-4" />
                    <span className="text-base font-medium text-slate-200 truncate max-w-xs">{file.name}</span>
                    <span className="text-xs text-slate-500 mt-1">{(file.size / 1024 / 1024).toFixed(2)} MB</span>
                  </>
                ) : (
                  <>
                    <Upload className="w-12 h-12 text-slate-600 mb-4" />
                    <span className="text-base font-medium">ফাইল এখানে ড্রপ করুন বা ক্লিক করুন</span>
                    <span className="text-xs text-slate-500 mt-2">শুধুমাত্র PDF ফাইল সাপোর্ট করে</span>
                  </>
                )}
              </div>
            </div>

            {isProcessing && (
              <div className="space-y-2">
                <div className="flex justify-between text-xs text-slate-400 mb-1">
                  <span>ফাইল ইনভার্ট হচ্ছে...</span>
                  <span>{progress}%</span>
                </div>
                <div className="w-full bg-slate-800 h-2 rounded-full overflow-hidden">
                  <div 
                    className="bg-indigo-500 h-full transition-all duration-300" 
                    style={{ width: `${progress}%` }}
                  ></div>
                </div>
              </div>
            )}

            {error && (
              <div className="flex items-center gap-2 text-red-400 text-sm bg-red-400/10 p-3 rounded-lg border border-red-400/20">
                <AlertCircle size={16} />
                {error}
              </div>
            )}

            {/* Action Button */}
            <button
              onClick={invertPDF}
              disabled={!file || isProcessing || !libLoaded}
              className={`w-full py-4 rounded-xl font-bold text-lg transition-all flex items-center justify-center gap-3
                ${isProcessing || !libLoaded ? 'bg-slate-800 text-slate-500 cursor-not-allowed' : 
                  file ? 'bg-indigo-600 hover:bg-indigo-500 text-white shadow-lg shadow-indigo-500/20' : 
                  'bg-slate-800 text-slate-500 cursor-not-allowed'}`}
            >
              {isProcessing ? (
                <>
                  <Loader2 className="animate-spin" />
                  অপেক্ষা করুন...
                </>
              ) : !libLoaded ? (
                <>লুডিং...</>
              ) : (
                <>
                  <RefreshCcw className="w-5 h-5" />
                  ইনভার্ট শুরু করুন
                </>
              )}
            </button>
          </div>
        ) : (
          /* Success State */
          <div className="text-center py-4 space-y-6">
            <div className="flex justify-center">
              <div className="bg-emerald-500/20 p-4 rounded-full">
                <CheckCircle2 className="w-16 h-16 text-emerald-400" />
              </div>
            </div>
            <div>
              <h2 className="text-2xl font-bold mb-1">সফলভাবে ইনভার্ট হয়েছে!</h2>
              <p className="text-slate-400 text-sm">নিচের বাটনটি ক্লিক করে ডাউনলোড করুন।</p>
            </div>
            
            <div className="p-4 bg-slate-800 rounded-xl flex items-center justify-between border border-slate-700">
              <div className="flex items-center gap-3 overflow-hidden text-left">
                <FileText className="text-indigo-400 flex-shrink-0" />
                <div className="overflow-hidden">
                  <p className="text-sm font-medium truncate">inverted_{file?.name}</p>
                  <p className="text-xs text-slate-500">কালার ইনভার্টেড PDF</p>
                </div>
              </div>
              <button 
                onClick={handleDownload}
                className="bg-emerald-600 hover:bg-emerald-500 p-3 rounded-lg transition-colors flex-shrink-0"
              >
                <Download size={20} className="text-white" />
              </button>
            </div>

            <div className="flex flex-col gap-3">
               <button 
                onClick={handleDownload}
                className="w-full bg-indigo-500 text-white py-3 rounded-xl font-bold flex items-center justify-center gap-2 hover:bg-indigo-400 transition-colors shadow-lg shadow-indigo-500/20"
              >
                <Download size={18} />
                ডাউনলোড করুন
              </button>
              
              <button 
                onClick={reset}
                className="text-slate-400 hover:text-white text-sm transition-colors flex items-center justify-center gap-2"
              >
                <RefreshCcw size={14} />
                নতুন ফাইল আপলোড করুন
              </button>
            </div>
          </div>
        )}
      </div>

      <div className="mt-12 text-center text-slate-600 text-xs">
        <p>© ২০২৪ PDF কালার ইনভার্টার টুল - দ্রুত এবং নিরাপদ</p>
      </div>
    </div>
  );
};

export default App;
