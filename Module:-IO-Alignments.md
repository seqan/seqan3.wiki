## Files


## Draft

align_file_out.hpp:
```c++
#pragma once

#include <string>
#include <variant>

// ==================================================================
// Align_file_out_traits
// ==================================================================

template <typename T>
concept bool Align_file_out_traits_concept = requires (T t)
{
    T::stream_type;
    T::valid_formats;

    T::valid_compression_formats;
};

struct Align_file_out_traits_default
{
#ifdef BOOST
    using stream_type = boost::io::filtering_ostream;
    using valid_formats = std::variant<Align_file_out_format_sam, Align_file_out_format_bam>;

    using _compressor_variant = std::variant<boost::io::gzip_compressor, boost::io::bzip2_compressor>;
    static constexpr std::vector<std::pair<std::string, _compressor_variant>> valid_compression_formats
    {
        { ".gz",  variant_alternative_t<0, _compressor_variant> },
        { ".bz2", variant_alternative_t<1, _compressor_variant> }
    };
#else
    using stream_type = std::ofstream;
    using valid_formats = std::variant<Align_file_out_format_sam>;
    static constexpr std::vector<std::pair<std::string, void>> valid_compression_formats{};
#endif
};

// ==================================================================
// Align_file_out
// ==================================================================

template <typename Align_file_out_traits = Align_file_out_traits_default>
    requires Align_file_out_traits_concept<Align_file_out_traits>
class Align_file_out
{
public:
    using Align_file_out_traits::stream_type;               // e.g. std::ostream concept
    using Align_file_out_traits::valid_compression_formats; // = std::vector<std::pair<std::string, T>>
    using Align_file_out_traits::valid_formats;             // = std::variant<gzip_compressor, Align_file_out_format_bam>

    // constructor with arg
    Align_file_out(std::string const & _file_name);

    // copy construction and assignment are deleted
    // implicitly because of unique_ptr, also we don't want multiple access to file
    Align_file_out(Align_file_out const &) = delete;
    Align_file_out & operator=(Align_file_out const &) = delete;

    // move construction and assignment are defaulted
    Align_file_out(Align_file_out &&) = default;
    Align_file_out & operator=(Align_file_out &&) = default;

    void writeRecord();
    // only tag-dispatch once for multiple writes
    void writeRecords();

protected:
    ~Align_file_out() = default;

private:
    /* file format */
    std::string file_name;
    stream_type stream;
    valid_formats format;

    /* private functions */
    void select_decompression(std::string const & compress_ext);
    template <size_t index>
    void assign_format(std::string const & ext);

    /* context? */
    query_seqs_type * query_seqs;
    query_ids_type * query_ids;

    std::string program_name;
    std::string program_version;
    bool write_sequence;
};

// ------------------------------------------------------------------
// public API
// ------------------------------------------------------------------

Align_file_out::Align_file_out(std::string const & _file_name) :
        file_name(_file_name)
{
    // open stream
#ifdef BOOST
    std::string compress_ext{get_compressed_file_extension(file_name, valid_compression_formats)};

    if (!compress_ext.empty())
    {
        select_decompression(stream, compress_ext);
        file_name = file_name.substr(file_name.size() - compress_ext.size(), file_name.size());
    }

    stream.push(file_sink(_file_name));
#else
    stream.open(_file_name, std::ios::binary);
#endif

    // initialize format handler
    std::string ext{get_file_extension(file_name)};
    select_format<0>(format, ext);
}

inline void Align_file_out::writeRecord()
{
    assert(!format.valueless_by_exception);
    std::visit([] (Align_file_out_format_concept & f) { f->writeRecord(); }, format);
}

inline void Align_file_out::writeRecords()
{
    assert(!format.valueless_by_exception);
    std::visit([] (Align_file_out_format_concept & f) { f->writeRecords(); }, format);
}

// ------------------------------------------------------------------
// private functions
// ------------------------------------------------------------------

inline void
Align_file_out::select_decompression(std::string const & compress_ext)
{
    for (auto const & pair : valid_compression_formats)
    {
        if (compress_ext == std::get<0>(pair))
        {
            std::visit([&stream] (auto & compressor) { stream.push(compressor); }, std::get<1>(pair));
            break;
        }
    }
}

template <size_t index>
inline void Align_file_out::select_format(std::string const & ext)
{
    if (index == variant_size_v<valid_formats>)
        throw std::runtime_error("No valid format found for this extension");
    else if (variant_alternative_t<index, valid_formats>::file_extensions().contains(ext))
        format = variant_alternative_t<index, valid_formats>{};
    else
        assign_format<index+1>(format, ext);
}
```

align_fil_out_format.hpp
```c++
#pragma once

namespace seqan3
{

template <typename T>
concept bool Align_file_out_format_concept = requires (T t)
{
    T::file_extensions();

    t.write_record();
    t.write_records();
};

} // namespace seqan3
```

align_file_out_format_sam.hpp
```c++
#pragma once

#include <vector>
#include <string>

namespace seqan3
{

class Align_file_out_format_bam
{
public:
    static const std::vector<std::string> file_extensions
    {
        {"bam"}
    };

    void write_record();
    void write_records();
};

static_assert(Align_file_out_format_concept<Align_file_out_format_bam>,
              "Align_file_out_format_bam does not satisfy Align_file_out_format_concept");

/** implementations **/


} // namespace seqan3
```
